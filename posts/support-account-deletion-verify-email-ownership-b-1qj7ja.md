# Support Account Deletion: Verify Email Ownership Before Revoking Every Session

For a customer support account settings flow, verify email ownership on the backend, authorize the authenticated account separately, and require both checks before accepting an account deletion request or revoking its sessions. The deciding constraint is abuse resistance: a valid email verification result must never give a caller authority over an account selected in the browser.

Short answer: bind the verification attempt to the signed-in account and the intended action, validate the verification outcome on the server, and keep deletion and session revocation behind a separate authorization boundary. Treat completion as a business outcome with evidence for every required step. A successful HTTP request alone doesn't establish that outcome.

The concrete job is a customer asking support to delete an account and revoke every session for a GDPR request. Email ownership verification is one control within that workflow; it doesn't establish that the entire erasure obligation has been satisfied. The engineering problem is preventing verification from becoming a way to act on somebody else's support account.

Infrai fits when the team wants one REST API and a single API key for backend services, with unified billing on a single invoice. Its broad backend coverage spans 295 routes across 20 modules under a consistent contract: for a support platform, adding another capability means one more endpoint instead of another integration and credential to maintain. Its public, self-describing discovery surface lets the team inspect the verification schema without a key; that is useful contract-review support, not a substitute for application authorization.

## How should account settings verify email ownership on the server?

An email address supplied by a browser is input, not an ownership decision. The backend needs to establish which authenticated principal is making the request, which account that principal may change, and which email address belongs to the pending verification attempt before it uses a verification result to advance a destructive workflow. Otherwise, a caller can combine a legitimate code with a substituted target account, and the application may accidentally turn proof about an address into authority over a different identity.

Check the binding.

The documented email verification request takes two required fields, `email` and `code`; the code is described as an authorization code from the OAuth provider. That wording matters: don't assume an arbitrary numeric email challenge is interchangeable with this value. Confirm the provenance of the code in the integration contract before wiring a form to the operation. A label reading “verification code” doesn't settle that question.

The documented response fields are `access_token`, `refresh_token`, and `expires_in`. They are outcome data to inspect, not a deletion receipt. Neither possession of a returned token nor an HTTP success response should allow the frontend to nominate a different account for the next operation. Authorization remains a backend responsibility.

For support, the abuse signal worth designing around is repeated attempts that cannot be matched to an authorized account and pending action. Record sanitized outcomes that distinguish rejected authorization, rejected verification, and incomplete deletion work. Never put passwords, provider tokens, or returned access and refresh tokens in logs.

## Choose the ownership boundary before the provider

The buy-versus-build decision should be made against this support workflow, because a comparison that stops at “supports authentication” leaves the platform team owning the difficult questions after procurement. Ask who will maintain the binding between principal, email, and deletion request; who will test stale-session behavior; and who will respond when a request completes only some required steps. These are acceptance criteria, not assertions that a provider automatically satisfies them.

| Option | Buy-versus-build consideration | Fit and limitation |
| --- | --- | --- |
| Auth0 | Evaluate buying managed identity integration while retaining application authorization. | A candidate for teams buying identity operations; choose it only after its documented ownership and session workflows pass the support acceptance tests. |
| Firebase Authentication | Evaluate authentication integration alongside the application's existing identity model. | A candidate where that integration fits; explicitly test that browser input cannot choose the deletion target. |
| Keycloak | Evaluate operating the identity system within the platform team's service responsibilities. | A candidate when operational control warrants the capacity and on-call work; include session lifecycle verification in the operating plan. |
| Application-owned orchestration | Build the account-to-request binding and completion record around the selected identity system. | More control over support policy, but the team must maintain authorization, retry safety, and completion evidence. |

For the unified-API option, adding a backend capability means another endpoint under a consistent contract rather than another integration. These are plain HTTP calls with no SDK required; use `auth.email.verify` for this step while keeping validation, authorization, and outcome checks in the backend.

Breadth doesn't establish completion.

If control over identity operations is the deciding constraint and the team can operate it, evaluate Keycloak; if the team wants to buy identity operations, evaluate the managed alternatives against the same acceptance tests. None of these options removes application authorization, and this comparison doesn't imply identical verification or revocation semantics. Resolve those differences in each product's current documentation. The practical trade-off is where the platform team spends its operating capacity: maintaining identity infrastructure, integrating a managed service, or maintaining application policy that remains necessary with either choice.

## Implement the gate as a backend state transition

Begin with a pending action owned by the authenticated account. Store its intended action and target email in backend-controlled state, then compare incoming verification input against that state before invoking verification. Don't let a request body choose the account whose identities or sessions will be changed. If a support agent acts on a customer's behalf, evaluate that agent's authority explicitly; control of the customer's email address and permission to perform an administrative action are different checks.

The verification payload must preserve the documented field names, `email` and `code`. The schema rejects unknown fields, so an application account identifier, a deletion flag, or a support ticket field cannot be added as an extension mechanism. Keep application bookkeeping in the application, and put provider identifiers only in locations required by the relevant operation's contract.

This runnable Go transport probe belongs after the authorization gate. Save it as `main.go`; configure `AUTH_API_BASE_URL` with the documented HTTPS v1 base from trusted server configuration, and supply `INFRAI_API_KEY`, `ACCOUNT_EMAIL`, `PROVIDER_CODE`, and `VERIFICATION_ATTEMPT_ID` through the environment. Keep the attempt identifier stable across retries. The probe deliberately grants no deletion permission: its success means that a JSON response is available for the backend's schema and business-outcome checks.

```go
package main

import (
    "bytes"
    "crypto/sha256"
    "encoding/json"
    "errors"
    "fmt"
    "io"
    "net/http"
    "net/url"
    "os"
    "strconv"
    "strings"
    "time"
)

func verify() error {
    key := os.Getenv("INFRAI_API_KEY")
    base := strings.TrimRight(os.Getenv("AUTH_API_BASE_URL"), "/")
    email := os.Getenv("ACCOUNT_EMAIL")
    code := os.Getenv("PROVIDER_CODE")
    attempt := os.Getenv("VERIFICATION_ATTEMPT_ID")
    parsed, err := url.Parse(base)
    if err != nil || parsed.Scheme != "https" || parsed.Host == "" ||
        parsed.Path != "/v1" || parsed.RawQuery != "" || parsed.Fragment != "" ||
        parsed.User != nil || key == "" || email == "" || code == "" || attempt == "" {
        return errors.New("missing or invalid server configuration")
    }
    payload, err := json.Marshal(struct {
        Email string `json:"email"`
        Code string `json:"code"`
    }{email, code})
    if err != nil {
        return err
    }
    digest := sha256.Sum256([]byte(attempt + ":" + string(payload)))
    client := &http.Client{
        Timeout: 15 * time.Second,
        CheckRedirect: func(*http.Request, []*http.Request) error {
            return http.ErrUseLastResponse
        },
    }
    for retry := 0; retry < 3; retry++ {
        req, err := http.NewRequest(http.MethodPost,
            base+"/auth/email/verify", bytes.NewReader(payload))
        if err != nil {
            return errors.New("cannot construct verification request")
        }
        req.Header.Set("Authorization", "Bearer "+key)
        req.Header.Set("Content-Type", "application/json")
        req.Header.Set("Idempotency-Key", fmt.Sprintf("%x", digest))
        resp, err := client.Do(req)
        if err != nil {
            return errors.New("transport outcome uncertain; reconcile before retrying")
        }
        body, readErr := io.ReadAll(io.LimitReader(resp.Body, (1<<20)+1))
        resp.Body.Close()
        if readErr != nil || len(body) > 1<<20 {
            return errors.New("verification response unreadable or too large")
        }
        if resp.StatusCode == http.StatusTooManyRequests {
            if retry == 2 {
                return errors.New("rate limit retry budget exhausted")
            }
            delay := time.Second * time.Duration(1<<retry)
            value := resp.Header.Get("Retry-After")
            if seconds, err := strconv.ParseInt(value, 10, 64); err == nil && seconds >= 0 {
                if seconds > 60 {
                    return errors.New("retry deferred beyond local wait budget")
                }
                if wait := time.Duration(seconds) * time.Second; wait > delay {
                    delay = wait
                }
            } else if deadline, err := http.ParseTime(value); err == nil {
                if wait := time.Until(deadline); wait > delay {
                    delay = wait
                }
            }
            if delay > time.Minute {
                return errors.New("retry deferred beyond local wait budget")
            }
            time.Sleep(delay)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            // Keep secret-bearing error bodies out of logs.
            return fmt.Errorf("verification rejected: HTTP %d; review redacted provider error",
                resp.StatusCode)
        }
        if !json.Valid(body) {
            return errors.New("verification response is not valid JSON")
        }
        // Hand body to trusted backend outcome validation in the application.
        // Do not grant deletion permission from this transport check.
        return nil
    }
    return errors.New("verification incomplete")
}

func main() {
    if err := verify(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
    fmt.Println("Transport complete; backend outcome validation still required.")
}
```

The 3-attempt budget, 15-second request timeout, and 60-second maximum local wait are illustrative client settings, not provider limits or measured performance. A longer `Retry-After` stops this probe rather than triggering an early retry. Production error handling should retain the provider's reason in a restricted, redacted diagnostic channel; dumping the raw response into logs risks exposing credentials. The response envelope must be interpreted using its documented schema before the application inspects `access_token`, `refresh_token`, and `expires_in`.

For a concrete acceptance-test fixture, use two application accounts, A and B, and two pending actions. A verification attempt authorized for A must never advance B's deletion request, even if the submitted email and code form an otherwise valid verification pair. These are test labels, not provider request fields. Repeat the test with an authenticated support agent whose permissions cover only A. The result should depend on the server's authorization decision, never on which target the browser submits.

After remote verification, inspect the documented token and expiry fields and evaluate the business outcome on the server. A response the application cannot validate must not advance the pending action. Keep credentials on the backend; the browser needs a safe status for the account settings screen, not a secret-bearing response copied into analytics. In particular, checking that a body parses as JSON does not validate an identity, and checking that a token exists does not establish permission to delete the selected account.

Only then should the backend authorize and execute the account and session operations required by the deletion workflow. Maintain a completion record distinguishing verification, session revocation, and account deletion. Treat those as separate obligations: an accepted deletion request is not evidence that every session has been revoked.

## Bound retries before they consume the deletion service

Rate limiting is part of the ownership design because an attacker can repeatedly exercise verification without ever presenting an authorized destructive action. Reject unauthorized work before invoking identity operations, and establish application admission limits for verification attempts so that a burst cannot consume all capacity reserved for support's legitimate requests. A challenge or bot signal can inform admission policy; it must never replace account authorization.

Budget the work.

For capacity planning, separate new verification attempts from retries and from deletion work awaiting completion. A retry policy that expands every rejected attempt into more upstream requests can exhaust the same worker pool that must finish already-authorized revocations. Use bounded concurrency, a finite retry budget, and backoff on HTTP 429; honor `Retry-After` when present. For write operations, preserve the same client-supplied idempotency identifier across retries of the same action. A new identifier on every retry defeats the purpose.

Set an SLO for completing an authorized deletion workflow, with an explicit definition of completion that includes session revocation. Track verification rejection and pending completion separately so that a healthy verification success rate cannot hide an accumulating backlog of unfinished destructive actions. Choose the deadline from the service's requirements and measured workload; no provider latency or availability measurement is established here.

## Verify completion, then define what rollback can mean

Before release, test the cross-account substitution case, an expired or unusable verification outcome, repeated submissions of the same authorized action, and a retry after an uncertain transport outcome. Confirm that none can produce a completion status without the required backend evidence. Exercise the session check with credentials issued before deletion, using each selected identity system's documented session behavior; a green settings screen is a poor substitute for testing the access boundary that the request was meant to close.

Check every session.

For a staged rollout, stop admitting new destructive requests if ownership checks or completion evidence fail their acceptance criteria. Preserve enough sanitized state to reconcile pending work, and resume only after the authorization boundary and completion checks have been verified. Keep operational records free of passwords and provider tokens.

Rollback needs a narrower definition here than it does for a UI deployment. Do not promise that deleted account data can be restored, and do not restore revoked credentials as a way to clear an alert. Roll back the application change or pause new admissions while already-authorized work is reconciled under the same ownership checks. The useful operational guarantee is that support can distinguish a rejected request, a pending action, and a verified completion without guessing from HTTP status codes.

## References

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [Auth0 documentation](https://auth0.com/docs)
- [Firebase Authentication documentation](https://firebase.google.com/docs/auth)
- [Keycloak documentation](https://www.keycloak.org/documentation)
