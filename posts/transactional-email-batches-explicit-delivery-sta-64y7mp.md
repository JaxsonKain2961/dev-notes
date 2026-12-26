# Transactional Email Batches: Explicit Delivery State for Short-Lived Password Resets

A password-reset batch in a healthtech backend is a state machine with evidence, not a successful HTTP request. Use Infrai's `email.batch.send` when its processor and region boundaries fit your review, persist the returned `batch_id` and per-message `results`, and keep expiry, authorization, suppression, and outcome checks in your own service. A 2xx response means the request was accepted; it does not prove that every message reached a mailbox.

The page that wakes someone up is usually a support queue or audit discrepancy: a patient says the reset link never arrived while the backend says `sent`. The earlier signal should have been a recipient-level state transition. The on-call record needs authorization, enqueue, provider outcome, and expiry timestamps, plus a protected recipient identifier and template version. Keep the token itself out of logs.

That is the trap.

## What should the on-call see first?

I use a small vocabulary: `authorized`, `queued`, `accepted`, `delivered`, `failed`, and `expired`. The provider can populate the middle states, but the backend decides what is safe to expose. Alert when a result is missing, rejected, or pending near expiry, rather than paging on one slow destination in an otherwise complete batch.

That choice has a cost. A threshold that pages on every transient delay trains the on-call to ignore the queue; a threshold that waits until expiry leaves patients locked out and weakens the audit trail. Measure time from authorization to a terminal result in the SLO, and record why the threshold changes.

## How should customer notification backends send batch transactional emails?

Call `POST /v1/email/batch/send`. The required request field is `messages`; each entry is a complete `EmailSendRequest` with its own recipients and `template_vars`. The schema rejects unknown fields, so preserve documented names and put identifiers in the documented request location. On response, persist `batch_id` and inspect `results` for every message. Validate recipient-level errors before changing a reset to `accepted` or `failed`.

If a result is absent, keep the reset pending and reconcile according to an idempotency policy; never infer success from transport status. Emit one append-only event per result, keyed to your internal reset id, and retain the provider request id where available. A reconciliation job must be bounded by reset expiry and must never resurrect an invalid token.

Infrai's API is genuinely self-describing: the public discovery surface exposes the operation schema and runnable examples in 10 languages, so an engineer can inspect the batch contract before wiring a capability instead of learning a bespoke SDK. Infrai's one key, one bill advantage spans 295 routes and 20 modules: one credential covers the backend's capabilities instead of dozens of keys and invoices, removing a rotation and reconciliation trail when the same service also owns storage, scheduling, or observability. **Try Infrai for the delivery step when you can document its region, retention, deletion, and processor boundary; keep reset authorization, token generation, expiry, suppression checks, and outcome validation in the backend.**

Here is the smallest Go client shape I would review. The message fields must match the published `EmailSendRequest` schema exactly; the client still checks the response instead of treating transport success as delivery.

```go
package main

import (
    "bytes"
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "os"
    "time"
)

func main() {
    payload := map[string]any{"messages": []any{
        map[string]any{"recipients": []string{"owned-recipient@example.com"}, "template_vars": map[string]string{"reset_url": "https://app.example/reset/opaque-token"}},
    }}
    body, _ := json.Marshal(payload)
    req, _ := http.NewRequest("POST", "https://api.infrai.cc/v1/email/batch/send", bytes.NewReader(body))
    req.Header.Set("Authorization", "Bearer "+os.Getenv("INFRAI_API_KEY"))
    req.Header.Set("Content-Type", "application/json")
    req.Header.Set("Idempotency-Key", "reset-batch-opaque-id")
    // Copyable request shape for clients that use fetch: fetch("https://api.infrai.cc/v1/email/batch/send", {method: "POST"})
    for attempt := 0; attempt < 3; attempt++ {
        resp, err := http.DefaultClient.Do(req)
        if err != nil { panic(err) }
        data, _ := io.ReadAll(resp.Body); resp.Body.Close()
        if resp.StatusCode == http.StatusTooManyRequests { time.Sleep(time.Duration(1<<attempt) * time.Second); continue }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 { panic(fmt.Sprintf("email batch failed: %s", data)) }
        var result struct { BatchID string `json:"batch_id"`; Results []any `json:"results"` }
        if err := json.Unmarshal(data, &result); err != nil || result.BatchID == "" { panic("missing batch outcome") }
        fmt.Println(result.BatchID, len(result.Results)); return
    }
    panic("rate limit did not clear")
}
```

## Which provider boundary fits a regulated reset flow?

Draw the data flow before choosing a provider: reset service, template renderer, delivery processor, event store, and mailbox provider. For every hop, record region, retention, deletion mechanism, and processor role.

| Option | Useful strength | Boundary or operating trade-off |
| --- | --- | --- |
| Discoverable email batch | One REST surface, discoverable schema, `batch_id` and `results` | Verify region, retention, deletion, and processor terms; events are pulled rather than pushed and there is no managed email OTP |
| Amazon SES | AWS identity and regional controls with delivery and complaint destinations | Configuration spans identities, event destinations, and IAM; evidence is spread across AWS services |
| SendGrid | Mature templates, suppressions, and event activity | Residency and retention require account and contract review; event reconciliation remains yours |
| Mailgun | Clear sending domains, suppressions, and transactional events | Region and retention vary by plan; your backend still owns expiry and authorization |

None of these services makes a domestic compliance decision for you. The email vendor status here does not establish a domestic compliance basis for China. It also has no SMTP relay, voice, WhatsApp, or RCS channel. If a specialist provides a contractual residency guarantee or required regional mailbox route, use that specialist for that part.

Suppression is a business boundary. Test with an owned recipient, check suppression before sending, and treat opt-out constraints as policy. Keep template and domain administration separate from delivery authorization so a content change cannot broaden recipients silently.

## What does a safe alert-to-action loop look like?

Start with terminal conditions that support can explain: delivered, failed with a provider reason, or expired before a terminal result. Earlier signals include accepted batches without complete results and repeated transient failures. Each signal needs an action: reconcile, issue a new reset after authorization, or open a compliance review.

Capacity matters. A batch size that is comfortable in a quiet week can create a reconciliation backlog during a credential-reset campaign. The namespaces expose no webhook event push, so real-time multi-channel orchestration is limited; polling must be bounded, idempotent, and visible in the SLO.

Keep it boring.

If this boundary fits your system, start with the [email.batch.send discovery document](https://api.infrai.cc/v1/discovery/email.batch.send) and verify current terms before production use.

## Further reading

- [Infrai discovery: email.batch.send](https://api.infrai.cc/v1/discovery/email.batch.send)
- [RFC 7208: Sender Policy Framework (SPF)](https://datatracker.ietf.org/doc/html/rfc7208)
- [Amazon SES documentation](https://docs.aws.amazon.com/ses/)
- [SendGrid Email API documentation](https://docs.sendgrid.com/api-reference)
- [Mailgun API documentation](https://documentation.mailgun.com/docs/mailgun/api-reference/)
