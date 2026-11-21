# Managed Over Custom SMS OTP for Receipt Recipient Phone Number Verification

Consider this proposed page: payment has settled, a receipt is waiting, and the customer cannot verify a phone number with an SMS OTP code to open it in the support portal. The on-call sees the age of the oldest blocked receipt and the number of affected orders. A successful message submission would be a poor reason to dismiss that page.

The customer still cannot retrieve the receipt.

Short answer: favor a managed SMS OTP verification capability over a custom challenge implementation when integration effort is the deciding constraint, provided it can enforce the challenge lifecycle and return the evidence your receipt workflow needs. For a Node.js application, make the caller responsible for the authenticated support session and the settled order; put challenge verification behind one explicit backend contract. Choose custom implementation only when a documented requirement cannot fit that contract and the team accepts ownership of challenge state, abuse controls, and operational testing.

This is a proposed engineering design, not an incident report or a measured service comparison. Its acceptance criteria are deliberately about receipt access. Sending a code is an intermediate action.

## What should have fired before the receipt access page?

Work backward from the blocked order. In this design, settlement creates the receipt delivery task; an SMS challenge belongs to the subsequent phone verification step for protected portal access. Keep those states distinct so an unsuccessful phone check cannot silently erase the obligation to send the receipt, and so a verification dependency doesn't become an undocumented prerequisite for generating it. If delivery itself requires verification under the application's policy, represent that wait explicitly.

The earlier signal should be the age of eligible tasks waiting at the verification boundary, accompanied by the count of tasks entering and leaving that state. Define eligibility before choosing a threshold: a customer who hasn't requested a code should not be counted as a failed verification attempt. Nor should an abandoned login automatically become a receipt delivery incident. A concrete candidate invariant is that each settled order has 1 durable receipt task, while multiple challenge attempts may belong to the same access session; those are design cardinalities, not traffic measurements.

Count the orders.

For an SLO, first decide whether the promise concerns receipt dispatch or authenticated retrieval, then define the denominator and deadline for that promise. Measure both workflows if both matter. An alert that divides verified sessions by all settled payments would mix customers who attempted access with customers who never did, making it difficult to tell an integration failure from ordinary inactivity. That's a schema problem before it's a threshold problem.

## Managed versus custom through an integration budget

A buy-versus-build discussion should name the work that remains after the first successful demonstration. The following table is an acceptance checklist for candidate designs, not a claim that every managed service supplies these behaviors. Reject a candidate that cannot demonstrate a required property.

| Integration concern | Buy a managed challenge capability | Build a custom challenge capability |
| --- | --- | --- |
| Challenge lifecycle | Confirm expiry, attempt limits, and single-use verification fit the application contract | Implement and test each transition, including concurrent submissions |
| Receipt association | Keep order authorization and receipt state in the application | Keep the same application responsibilities alongside challenge storage |
| Operational evidence | Require distinguishable accepted, rejected, and unavailable outcomes | Define those outcomes and instrument the state transitions |
| Capacity | Establish usable request limits and a bounded queue policy | Size workers and state storage, then test the selected limits |
| Change ownership | Budget for adapter changes and contract validation | Budget for implementation changes and ongoing challenge operations |

The managed option wins this scenario if its demonstrated lifecycle removes implementation work without forcing the support application to infer what happened. A transport-only capability does not satisfy that condition: under this design it leaves challenge creation, comparison, expiry, and consumption in the application's implementation budget. The limitation is material: managed ownership is unsuitable when the required lifecycle cannot be represented by the available contract. Custom ownership then becomes the candidate to evaluate, with the operational burden included.

Write that requirement down before committing the platform roadmap; otherwise, the apparent saving in integration work can be an unestimated operational commitment. Compare engineering time, on-call responsibilities, retention requirements, and exit work.

Unit pricing cannot answer those questions.

## How should code verify a phone number with SMS OTP?

For someone seeking a Node.js phone verification example, the useful integration boundary is the server-side operation that accepts a submitted code and returns a verification decision. The Node.js handler should derive the customer identity from its authenticated session, check authorization for the order, and supply the challenge reference associated with that session. It should not accept a browser's assertion that the receipt belongs to that customer.

The focused Go example below defines the backend side of that contract. It deliberately delegates challenge mechanics to an interface: an implementation must verify the binding to the subject, phone, and purpose, enforce expiry and attempt limits, and consume a successful challenge atomically. Returning true is a strong contract. A message submission acknowledgement cannot implement it.

```go
package receiptcheck

import (
    "context"
    "errors"
    "time"
)

var ErrInput = errors.New("incomplete verification request")

type Attempt struct {
    Subject   string
    Phone     string
    Challenge string
    Code      string
    Purpose   string
}

type Verifier interface {
    // Enforce binding, expiry, attempt limits, and atomic consumption.
    VerifyAndConsume(context.Context, Attempt) (bool, error)
}

type Metrics interface {
    // Record only the bounded outcome label and elapsed time.
    ObserveVerification(outcome string, elapsed time.Duration)
}

type Service struct {
    Verifier Verifier
    Metrics  Metrics
}

func (s Service) VerifyPhone(ctx context.Context, a Attempt) (bool, error) {
    started := time.Now()
    outcome := "unavailable"
    defer func() {
        s.Metrics.ObserveVerification(outcome, time.Since(started))
    }()

    if a.Subject == "" || a.Phone == "" ||
        a.Challenge == "" || a.Code == "" {
        outcome = "invalid_input"
        return false, ErrInput
    }
    a.Purpose = "receipt_access"

    accepted, err := s.Verifier.VerifyAndConsume(ctx, a)
    if err != nil {
        return false, err
    }
    if !accepted {
        outcome = "rejected"
        return false, nil
    }
    outcome = "accepted"
    return true, nil
}
```

Construct the service with non-nil verifier and metrics implementations, and pass a context with an application-selected deadline. This snippet is an adapter boundary, not a complete OTP generator or a deployable authentication system. It has 4 outcome labels and never supplies the submitted code, phone number, or challenge reference to the metrics interface. Instrument waiting task age separately in the receipt worker, where durable workflow state is available.

There is a consequential gap after a true result: persisting the application's access grant. Require a recovery design for the case where challenge consumption succeeds but that write fails. One candidate is a durable verification result that the application can reconcile against the same session and purpose; another is an integrated transaction when the selected storage boundary permits it. Test the actual mechanism.

Blindly resubmitting a consumed challenge isn't a recovery plan.

## Prove the transition before widening the rollout

Test an accepted code, a rejected code, expiry, an exhausted attempt budget, and 2 concurrent submissions against the same challenge. Under the single-use contract, at most 1 of those concurrent submissions may consume it successfully. Also test a response that is lost after consumption, because that exercises the recovery boundary rather than merely the happy-path adapter. These are proposed acceptance tests, not claims about a particular implementation.

Before deployment, make the capacity worksheet account for settlement bursts, verification requests, repeated code requests, retries, and reconciliation work separately; one payment does not imply one backend call under this workflow. Choose explicit concurrency and queue bounds. Exercise saturation with the same retry policy the application will deploy, and verify that rejected codes do not trigger automatic replacement messages. Otherwise the test is measuring a different workload from the one the on-call will inherit.

Start the rollout with a bounded cohort and compare eligible waiting tasks, accepted transitions, and unavailable outcomes. Keep the previous access path available according to the application's access policy. A rollback must preserve outstanding receipt obligations and must not convert an unverified session into an authorized one.

## Set the threshold against the promise

Favor managed challenge ownership here when the acceptance tests establish the required lifecycle and recovery behavior with less integration work. Keep the receipt ledger, authorization decision, and SLO definition explicit regardless of that choice. Email authentication is a separate boundary: RFC 6376 defines DKIM signatures for email, so a DKIM result is not evidence that this SMS challenge was accepted.

Close the alert loop by setting the page threshold from the receipt promise and the measured waiting-time distribution, then checking whether there is enough time left to act. Use an earlier warning for a growing eligible backlog when it provides useful intervention time. Don't invent a universal latency number for a workflow whose deadline hasn't been agreed.

An overly low threshold makes normal waiting look like an incident. The cost is repeated investigation, interruptions, and pressure to mute the alert; an overly high threshold leaves support discovering blocked receipt access through customer complaints. Review both false pages and missed obligations after rollout. The threshold earns its place by creating an actionable window.

## References

The source below supports the email signature boundary only; the receipt workflow and verification contract above are proposed design requirements.

## Further reading

- RFC 6376, DomainKeys Identified Mail (DKIM): https://datatracker.ietf.org/doc/html/rfc6376
