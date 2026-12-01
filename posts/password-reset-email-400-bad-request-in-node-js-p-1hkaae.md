# Password Reset Email 400 Bad Request in Node.js — Property Signup DKIM Triage

Short answer: treat a 400 on a signup verification email as a contract failure at the sending boundary until the request is proven valid. For a property-management application, keep the signup transaction independent from the email call, validate the `From` identity against the configured domain, and record the redacted response without putting secrets or the verification token in logs. DKIM and DMARC are delivery evidence; they do not make an invalid API payload valid.

Do not retry it.

The decision rule is simple: classify the failure as request validation, sender authentication, transport, or recipient policy. Retry only after the class is known. A 400 is normally deterministic, so retrying it five times creates noise and makes the signup path harder to reason about.

## How should a password reset email 400 bad request change the signup retry?

An address can look valid to a human and still fail the sending service's accepted-sender contract. The visible address may use a domain that has not been verified, a subdomain different from the verified identity, or a display name accidentally serialized as the whole `From` value. The API may also reject a missing recipient, an empty subject, malformed JSON, or a field with the wrong type. Those checks are separate from DNS authentication.

For this scenario, the sender should be a stable application identity such as `accounts@mail.example.org`, while the verification link points back to the property portal. Do not construct the sender from the resident's email, lease identifier, or arbitrary property name. A tenant's address belongs in `To`; it has no authority over the sender domain.

SPF describes which hosts may send for a domain, DKIM signs message content with a domain, and DMARC evaluates alignment between the authenticated domain and the visible `From` domain. These standards help a receiving system assess a message after a request has been accepted. They cannot repair a rejected API request.

## The five-stage boundary runbook

Start with the exact request shape captured by a redacted test fixture. Compare the `From` domain, recipient format, content type, and required fields with the sending API contract. Do not paste a production token into a local shell; the diagnostic value is in the payload shape and response classification.

Next, check domain state in the sending account and DNS. Verify the exact domain and subdomain used by the visible sender, then inspect the published DKIM records and DMARC record for the organizational domain. Retain lookup time and resolver in the incident notes because DNS answers can be cached.

Third, test the application boundary with a controlled recipient, fixed subject, and placeholder link. If it succeeds, vary one field at a time: sender, recipient, subject, then template data. That turns a vague 400 into a small decision tree.

The common initial assumption is that “unverified DKIM” explains every sender error. It does not. A property portal can have correct DNS records and still send a bad request because a deployment selected `mail.example.org` while the account had verified `example.org`, or because a serializer placed the display name in the address field. Those cases need different fixes, and only the request and the exact identity used at the boundary can distinguish them.

Fourth, verify response handling. Persist a provider message identifier only after an accepted request, and map stable validation failures to a non-retryable result. The account can remain pending verification while the user receives a generic retry message; the system should not issue unlimited new tokens because an email call failed.

That is the boundary.

Finally, verify delivery separately from acceptance. Check the message event, DKIM result, DMARC alignment, bounce or complaint signal, and token age. The SLO is a chain: request acceptance, delivery evidence, and successful verification within the token lifetime. A single “email sent” counter hides too much.

Here is the boundary shape I want in a Node.js service, expressed as a small generic interface. The adapter owns authentication headers and wire details; the signup service owns identity validation, token lifetime, and user state.

```go
package mailboundary

import (
    "context"
    "errors"
    "net/mail"
    "strings"
)

type Message struct {
    From string
    To string
    Subject string
    Body string
}

var ErrNonRetryable = errors.New("non-retryable message validation failure")

func Validate(m Message, allowedDomain string) error {
    from, err := mail.ParseAddress(m.From)
    if err != nil || !strings.HasSuffix(strings.ToLower(from.Address), "@"+strings.ToLower(allowedDomain)) {
        return ErrNonRetryable
    }
    if _, err := mail.ParseAddress(m.To); err != nil || strings.TrimSpace(m.Subject) == "" || strings.TrimSpace(m.Body) == "" {
        return ErrNonRetryable
    }
    return nil
}

type Sender interface {
    Send(context.Context, Message) (string, error)
}

func SendVerification(ctx context.Context, sender Sender, m Message) (string, error) {
    if err := Validate(m, "mail.example.org"); err != nil {
        return "", err
    }
    return sender.Send(ctx, m)
}
```

The example returns one non-retryable class for local validation. In production, the adapter should preserve the upstream status and a redacted error code, while queue policy decides that a stable 400 is not eligible for exponential retry. A timeout or documented transient server response belongs to a different class.

## What should capacity planning and observability prove?

The email call consumes connection slots, queue capacity, DNS lookups, provider quota, and operator attention. Size the queue for the burst expected after a property import or leasing campaign, then make the signup endpoint bounded: one enqueue, one pending state, and a clear retry policy. Do not let provider latency become database-transaction latency by default.

I would put four measurements on the dashboard: validation failures by reason, accepted messages by sender identity, delivery events by domain, and verification completion within the token SLO. Add queue age and retry count. A useful alert is a sudden rise in invalid-sender responses for one deployment, not a raw count of all 400s across unrelated templates.

The audit record needs correlation ID, template version, sender domain, redacted recipient domain, response class, and message ID when one exists. It should not contain the reset or verification token. Account-recovery material retains value after the request is complete.

## Verification, rollback, and the buy-versus-build boundary

Before enabling a new sender, run five cases: valid sender and recipient, unverified sender domain, malformed recipient, provider timeout, and accepted message followed by a bounce. Assert that only transient cases enter retry, that pending signup is recoverable, and that the user-facing message does not reveal whether an account exists.

Rollback should be a configuration change to the last verified sender and template version, followed by draining or quarantining messages built with the new identity. Do not roll back DNS records as the first response; DNS changes propagate and can remove evidence needed for diagnosis. Keep the old identity available until messages created before deployment reach a terminal state.

The managed-service versus self-hosted decision belongs at this boundary. A managed sender reduces the code and operational surface around reputation, feedback events, and DNS guidance, but adds an external contract and dependency during incidents. The limitation is that this approach is not suitable when the account must keep the full message path inside an existing controlled network; choose a self-hosted path only if that control is worth the added on-call work. A self-hosted MTA gives more control over that path while transferring reputation, abuse handling, feedback processing, and on-call load to the platform team. Self-hosting is not suitable when the team cannot staff those duties during a delivery incident. The trade-off is explicit: integration effort falls on one side, operational ownership rises on the other. The deciding evidence should be the team's ability to operate the complete SLO chain, not the number of SDK methods.

A good runbook ends with a falsifiable result: the sender identity is accepted, authentication records align, the message receives a terminal event, and a test user can verify before token expiry. Anything less proves only that one HTTP request returned successfully.

## References

- RFC 5321, Simple Mail Transfer Protocol: https://www.rfc-editor.org/rfc/rfc5321
- RFC 6376, DomainKeys Identified Mail (DKIM) Signatures: https://www.rfc-editor.org/rfc/rfc6376
- RFC 7489, Domain-based Message Authentication, Reporting, and Conformance (DMARC): https://www.rfc-editor.org/rfc/rfc7489
- Federal Trade Commission, CAN-SPAM Act compliance guide for business: https://www.ftc.gov/business-guidance/resources/can-spam-act-compliance-guide-business
- Resend documentation, Introduction: https://resend.com/docs/introduction
