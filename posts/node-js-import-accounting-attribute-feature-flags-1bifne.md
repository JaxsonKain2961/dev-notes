# Node.js Import Accounting: Attribute Feature Flags API 429 Retry Demand

Gate feature flag polling with a shared retry budget, and alert on missing committed import results through a separate monitoring path. TL;DR: For scheduled e-commerce imports, a feature flags API returning HTTP 429 should delay configuration refresh without making an empty catalog update look successful; attribute the resulting polling work to the import owner so that a retry storm cannot disappear into a platform-wide bill.

A Node.js polling client needs an explicit answer to three questions: when may it request configuration again, which previously validated configuration may the importer use, and when must the result monitor declare the scheduled output overdue? Those are separate decisions. Treating them as one retry loop leaves the platform team unable to distinguish throttled configuration reads from a genuinely stalled import.

## What should page when a feature flags API returns 429 during imports?

Page on overdue committed results, with a documented allowance for legitimate no-change imports. A successful configuration fetch says nothing about whether a scheduled import produced its required outcome. Likewise, a request rejected with 429 does not establish that the import itself failed. RFC 6585 defines the response as rate limiting and permits a Retry-After header; it does not define your import's success condition.

Define that condition first. An illustrative completion record might contain an import owner, a scheduled window, a configuration revision, a completion status, and the number of committed results. These are proposed application fields, not an existing API contract. Record an explicit successful no-change outcome when appropriate; otherwise a valid empty input and a worker that never reached its commit point become indistinguishable. Keep the evidence outside the polling process so that a dead poller cannot also silence the missing-result check.

Silence needs interpretation.

For an example policy, suppose an import is due every 30 minutes, its completion allowance is 10 minutes, and the observer checks once per minute. Those numbers are design inputs, not measured performance. Define the SLO against eligible scheduled windows that produce a valid completion by their deadline, and define eligibility for planned pauses before counting the denominator. The observer should evaluate the completion deadline even while configuration refresh is throttled. A stale configuration alert belongs alongside that signal, with its own threshold and owner.

The pitfall is resetting the completion deadline whenever a retry starts. That makes continued effort look like progress and can postpone the missing-result alert indefinitely. Anchor the deadline to the scheduled window.

## Bound polling before attributing its cost

Start with capacity arithmetic. If 120 independent processes poll once every 30 seconds, their nominal demand is 4 requests per second before retries; this is an illustrative workload calculation, not a claim about any service's quota. A synchronized restart can concentrate those requests into a burst. A deployment that temporarily doubles the active processes changes the demand again, even though nobody changed the polling interval. A per-process retry cap is therefore insufficient as a fleet policy. Assign one refresh owner per configuration scope where the architecture permits it, or enforce an aggregate request budget at a shared boundary. Avoid assuming that a particular SDK already provides this behavior. Establish whether the quota applies to an account, credential, resource, or another scope from the actual service contract; 429 alone does not identify that scope. For each refresh attempt, record bounded dimensions such as import owner, environment, outcome, and attempt class. Distinguish a scheduled poll from a retry, count accepted refreshes separately from throttled attempts, and expose configuration age. Keep individual run identifiers in event records rather than attaching an unbounded series of identifiers to every metric. The goal is to connect retry demand to the team controlling the schedule while retaining enough evidence to explain a missed result.

Do that arithmetic again for deployment overlap.

Cost attribution has a limitation: an attempt count describes demand; it isn't an invoice. Shared refreshes need an explicit allocation rule, such as allocating common refresh work by the import groups that consume it, with unattributed work kept visible. Do not silently charge the last importer that happened to trigger a refresh. For buy-versus-build planning, include operation and maintenance work as well as any contracted charges.

## Implement a bounded retry decision

For the Node.js client, specify the policy independently of its timer library: parse Retry-After, respect the server's minimum delay, apply exponential backoff with jitter, and stop automatic retries when either the attempt budget or the allowed wait is exhausted. RFC 9110 permits Retry-After as either delay seconds or an HTTP date. A malformed value needs a deliberate fallback. A server minimum beyond the local wait allowance should produce a deferred decision, rather than an early retry created by clamping the header.

The following Go reference implements only that scheduling decision. It makes the policy inspectable across runtimes; it is not a Node.js SDK example or a complete HTTP client. Pass the raw header and a fresh sample from a uniform random source, then use the returned delay through a cancellable timer. The initial request is outside this function's four-retry budget.

```go
package polling

import (
    "math"
    "net/http"
    "strconv"
    "strings"
    "time"
)

func RetryDelay(raw string, retry int, now time.Time, sample float64) (time.Duration, bool) {
    const maxWait = 2 * time.Minute
    if retry < 0 || retry >= 4 || math.IsNaN(sample) || sample < 0 || sample >= 1 {
        return 0, false
    }

    floor := time.Duration(0)
    value := strings.TrimSpace(raw)
    digits := value != ""
    for _, c := range value {
        if c < '0' || c > '9' {
            digits = false
            break
        }
    }
    if digits {
        seconds, err := strconv.ParseUint(value, 10, 64)
        if err != nil || seconds > uint64(maxWait/time.Second) {
            return 0, false
        }
        floor = time.Duration(seconds) * time.Second
    } else if date, err := http.ParseTime(value); err == nil && date.After(now) {
        floor = date.Sub(now)
    }
    if floor > maxWait {
        return 0, false
    }

    backoff := time.Second * time.Duration(1<<uint(retry))
    if floor < backoff {
        floor = backoff
    }
    room := maxWait - floor
    jitterWindow := backoff
    if jitterWindow > room {
        jitterWindow = room
    }
    jitter := time.Duration(sample * float64(jitterWindow))
    return floor + jitter, true
}
```

The example deliberately adds jitter after the larger of the server minimum and the local backoff. Full jitter applied directly to Retry-After could schedule a request earlier than the server requested. Here, an absent or malformed header falls back to local backoff, a past HTTP date adds no server delay, and an excessive valid delay returns false. Treat false as a handoff to the outer scheduler and configuration policy; it must not become an immediate retry through another code path.

Bound the surrounding HTTP operation too: use a request deadline, release response resources, permit only one in-flight refresh for a scope, and make shutdown cancel pending waits. A retry limit that applies only to the timer leaves an overlapping regular polling loop free to keep sending requests. Suspend that loop until the next eligible refresh time, and ensure that transport-level retries do not multiply the application budget.

Keep previously validated configuration with its revision and last successful refresh time. Whether an import can use it depends on the flag's purpose: a catalog presentation experiment and a control that disables unsafe processing need different stale-data policies. Feature toggle categories have different operational needs, as Fowler's treatment explains. Write the decision down; a generic rule to keep running forever on cached values is not a defensible safety policy.

## Verify the result signal and the allocation rule

Exercise both sides of the boundary before rollout. Inject a 429 with delay seconds, another with a future HTTP date, a missing header, a malformed header, and a valid delay beyond the two-minute allowance. Check that no refresh starts before its scheduled time, the retry budget stops after four retries, and a normal polling tick cannot bypass the delay. Use a controllable clock and deterministic random samples for these checks. Then test cancellation while the client waits.

The decisive integration check is different: withhold an import's completion record while allowing refresh attempts to continue. The missing-result signal should still become overdue at the original deadline. Also exercise a legitimate no-change completion and confirm that the monitor accepts it only under the documented success contract. A green retry test cannot establish either behavior.

| Buy-versus-build decision | Evidence to require before buying | Work to budget when building |
| --- | --- | --- |
| Refresh coordination | Documented quota scope and retry behavior | Shared admission, cancellation, and deployment overlap |
| Result monitoring | Independent completion evidence and deadline checks | Observer ownership, no-change semantics, and alert tests |
| Cost attribution | Exportable usage with sufficient owner dimensions | Allocation rules, bounded metrics, and reconciliation |

This table is an evaluation checklist, not a claim that a service supplies those features. Ask who owns the alert at night and who can explain an allocation dispute. The trade-off is operational ownership: a managed component may reduce maintenance while introducing a contract dependency; a self-hosted component gives the team direct control while consuming engineering capacity. Self-hosting is not suitable when the team cannot staff its observer and refresh coordinator. Require evidence for the particular boundary being delegated.

## Roll out without erasing the deadline

Deploy the observer in shadow mode first and compare its decisions with committed import evidence. Then enable paging for a limited import group whose owner and escalation path are explicit. Compare scheduled polls, retries, configuration age, overdue windows, and unattributed demand before expanding; a lower request count alone does not prove that imports are healthy.

Preserve the evidence.

Rollback should restore the previous refresh policy or a validated configuration revision under the documented stale-data rule. Keep the independent observer running and preserve scheduled-window identifiers so that rollback cannot reset an overdue deadline. If an import must pause because its configuration is no longer safe to use, record the pause explicitly and route the missed-result condition to its owner.

The operating rule is straightforward: configuration refresh consumes a bounded budget, import success requires durable outcome evidence, and shared work follows an explicit allocation rule. Capacity planning and SLO review can then use the same record of what was attempted, what completed, and which team owned the demand.

## References

- https://martinfowler.com/articles/feature-toggles.html
- https://www.rfc-editor.org/rfc/rfc6585.html#section-4
- https://www.rfc-editor.org/rfc/rfc9110.html#section-10.2.3
- https://pkg.go.dev/net/http#ParseTime
- https://pkg.go.dev/strconv#ParseUint
