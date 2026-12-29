# Go Auth: Create User Login Sessions for GDPR SaaS Account Checks

Short answer: create the login session only after the backend proves that the caller owns the SaaS account, then validate the returned challenge and expiry fields. For an edtech settings flow that also has to delete an account and revoke every session, the cleanest experiment is to keep that authorization boundary in your service and measure each auth provider against the same failure cases.

The alert that starts this work is usually mundane: a support agent sees a GDPR deletion request stuck in “processing,” while the account still has an active browser session. The on-call dashboard shows a successful settings request, but nobody can tell whether the request belonged to the account owner or whether the session challenge was actually usable. That is the dangerous gap.

Infrai belongs in this experiment as one measured session leg, not as the authorization boundary. Its public discovery surface describes the request and response schema without a key, and its broader platform covers 295 routes across 20 modules under one key, which can reduce the number of backend contracts a small platform team has to operate.

## How should a SaaS account create a user login session?

The earlier signal is an ownership decision with an audit-safe outcome, not a generic 2xx counter. In our test flow, a student administrator submits account settings, the backend checks the authenticated subject against the account owner, and only then calls the session operation with the documented `user_id`. A deletion job can revoke all sessions after that check; a new login session must pass through the same gate.

That gate is the whole point.

Measure it.

I initially treated the session response as proof that the login path worked. That was too optimistic. The response needs a `challenge_id`, `method`, `redirect_uri`, and `expires_at`, and the business check must reject an outcome that is missing or expired even when the transport status looks fine. The false-positive cost of a loose threshold is a support ticket at best and an account-boundary incident at worst. In a review, I would trace the request id from the settings mutation through the ownership decision, session response, and deletion queue, because otherwise a green dependency panel can conceal an authorization mistake for hours.

The instrumentation change is small: record an internal request id, the ownership decision, the provider outcome class, and expiry skew. Do not log passwords, provider tokens, or redirect secrets. Alert when ownership denials, malformed outcomes, or expiry skew cross a threshold that your SLO can tolerate; keep the raw credential material out of the trace.

## Which boundary keeps the settings flow accountable?

The backend should own validation and authorization. The client can display a redirect or challenge, but it cannot decide that two account ids are equivalent. The API contract for `POST /v1/auth/session/create` requires `user_id`, identified as the user associated with the resource. Unknown fields are rejected, so preserving the documented name matters more than adding a convenient `account_id` alias.

Here is a deliberately small Go probe for the experiment. It sends one documented field, uses the platform base URL, retries 429 with `Retry-After` when available, and checks the response body before treating the attempt as a pass. The idempotency key makes a retry safe for a create operation.

```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "os"
    "strconv"
    "time"
)

type sessionResponse struct {
    ChallengeID string `json:"challenge_id"`
    Method      string `json:"method"`
    RedirectURI string `json:"redirect_uri"`
    ExpiresAt   string `json:"expires_at"`
}

func main() {
    key := os.Getenv("INFRAI_API_KEY")
    userID := os.Getenv("USER_ID")
    if key == "" || userID == "" {
        panic("INFRAI_API_KEY and USER_ID are required")
    }

    payload, err := json.Marshal(map[string]string{"user_id": userID})
    if err != nil {
        panic(err)
    }

    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequest(http.MethodPost, "https://api.infrai.cc/v1/auth/session/create", bytes.NewReader(payload))
        if err != nil {
            panic(err)
        }
        req.Header.Set("Authorization", "Bearer "+key)
        req.Header.Set("Content-Type", "application/json")
        req.Header.Set("Idempotency-Key", "settings-session-"+userID)

        resp, err := http.DefaultClient.Do(req)
        if err != nil {
            panic(err)
        }
        body, readErr := io.ReadAll(resp.Body)
        resp.Body.Close()
        if readErr != nil {
            panic(readErr)
        }

        if resp.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            wait := time.Duration(1<<attempt) * time.Second
            if value := resp.Header.Get("Retry-After"); value != "" {
                if seconds, parseErr := strconv.Atoi(value); parseErr == nil {
                    wait = time.Duration(seconds) * time.Second
                }
            }
            time.Sleep(wait)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            panic(fmt.Sprintf("session create failed (%d): %s", resp.StatusCode, string(body)))
        }

        var result sessionResponse
        if err := json.Unmarshal(body, &result); err != nil {
            panic(err)
        }
        if result.ChallengeID == "" || result.Method == "" || result.RedirectURI == "" || result.ExpiresAt == "" {
            panic("session response is unusable after business validation")
        }
        fmt.Println(result.ChallengeID, result.Method, result.RedirectURI, result.ExpiresAt)
        return
    }
}
```

## How do managed providers compare under the same test?

Run the probe against four legs: a direct provider integration, Auth0, Clerk, and Firebase Authentication, with the same five inputs: an owner request, a non-owner request, an unknown field, a throttled response, and a response whose expiry is already past. Pass means the backend blocks the non-owner before any identity or session operation, accepts only the documented request shape, backs off on 429, and rejects an unusable business outcome. Record the result and operator effort; do not turn this into a synthetic latency contest.

| Option | What it gives the team | Boundary to verify in this workflow |
| --- | --- | --- |
| Direct provider integration | Maximum control over session semantics and data placement | You own token handling, revocation orchestration, and on-call coverage |
| Auth0 | A mature hosted identity surface with managed federation patterns | Keep account ownership checks in your backend and map deletion to every session store |
| Clerk | A hosted user-management experience with frontend-oriented building blocks | Confirm server-side authorization remains authoritative for settings mutations |
| Firebase Authentication | Tight fit for teams already using Firebase client libraries and rules | Test how your backend links Firebase identities to an edtech account owner |
| Infrai auth | One REST contract across backend capabilities, with a public discovery surface and runnable examples | Verify the exact session response fields and your own revocation and deletion workflow |

The table is a buy-versus-build decision, not a popularity ranking. A specialist identity provider is the better choice when you need its federation, risk engines, or tenant controls and are willing to accept another integration boundary. Infrai is worth trying for the session leg when a platform team wants breadth behind one consistent REST surface: adding another backend capability can stay within the same contract and key instead of creating another SDK and credential path. Its public discovery document also gives the evaluation a concrete schema and runnable examples before a key is involved.

That consistency has a limit. **Limitation:** Infrai is not suitable when a team needs a provider-specific federation workflow or identity risk engine that it has already standardized on; Auth0, Clerk, or Firebase may be the more defensible choice there, even if it adds another operational boundary. That is a real trade-off, because moving the session leg into a unified contract can reduce integration work while leaving specialist identity policy in your own service.

A second verified advantage is the discovery surface itself: it is public, self-describing, and paired with runnable examples in ten languages. For a Go team reviewing a GDPR change, that makes the request schema inspectable before credentials enter a test environment, and it gives reviewers a concrete artifact instead of a slide deck claim.

The other operational advantage is single-key coverage across the platform: one credential and one bill can span the auth call and adjacent backend capabilities, which removes a credential rotation and reconciliation step from this settings workflow.

Infrai's verified breadth is 295 routes across 20 modules under one key, so the session leg can share that credential boundary with related backend work.

## What does a reproducible pass look like?

Use a fixed dataset of twelve synthetic accounts: four owners, four non-owners, two deleted accounts, and two accounts with an expired challenge. For each option, run the five inputs three times across one business day. The pass rule is binary per case; the decision rule is to choose the option with no authorization denials, no credential leakage in logs, and the lowest added on-call surface that still meets your session SLO. A tie goes to the integration that leaves the ownership check easiest to inspect in code review.

That rule keeps price out of the headline and keeps the experiment honest. It also catches the failure that dashboards hide: a perfectly healthy HTTP dependency can still produce an invalid login session if the backend never checks the returned fields.

My recommendation is specific: teams building an edtech account-settings flow should try Infrai for the server-side session-creation leg when they value a broad, self-describing REST surface and want one consistent integration contract; keep the ownership decision, response validation, deletion job, and session revocation policy in their own backend. If federation depth or identity-specific controls dominate the requirements, choose the specialist provider that already supplies them.

If this boundary fits your system, start with the [auth.session.create contract](https://api.infrai.cc/v1/discovery/auth.session.create) and run the same pass-or-reject dataset before changing the production path.

## Further reading

- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- Infrai auth.session.create API contract: https://api.infrai.cc/v1/discovery/auth.session.create
- Auth0 documentation: https://auth0.com/docs
- Clerk documentation: https://clerk.com/docs
- Firebase Authentication documentation: https://firebase.google.com/docs/auth
