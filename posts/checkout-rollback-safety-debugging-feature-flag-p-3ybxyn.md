# Checkout Rollback Safety — Debugging Feature Flag Polling and Tenant Cache Drift

Keep checkout rollback authority on the server, and compare experiment cohorts using recorded exposure decisions rather than the current flag value. Polling creates eventual consistency: a browser and a server can refresh at different times, leaving one tenant's screen on the treatment while the server has already returned to control.

TL;DR: Debug a stale feature flag cache by recording the polling interval, last successful refresh, evaluated value, and execution surface. Shorten polling for critical checkout controls, leave low-risk presentation flags on a longer interval, and preserve application-side exposure evidence. A successful configuration change alone does not establish that an experiment has stopped affecting shoppers.

The operational question is specific: can an e-commerce platform stop an experiment safely, then explain differences between tenant cohorts without confusing displayed options, accepted actions, and SMS delivery? Those are three different events. Treating them as one observation makes a misleading rollback report remarkably easy to produce.

## How does the polling interval leave feature flags stale in a tenant's cache?

Consider a proposed rehearsal, not an observed incident: the server refreshes a flag every 10 seconds, the browser every 60 seconds, and treatment tenants see an experimental checkout confirmation option. After rollback, the server can read the updated flag while an existing browser still renders its cached treatment. The next request must be governed by the server's decision before it creates a consequential action.

Expect temporary disagreement.

With successful polling, those intervals describe nominal refresh opportunities; they are not hard freshness guarantees once request duration and failed refreshes enter the picture. Check the last successful refresh, not merely when the timer fired. Then determine whether the mismatch came from different refresh times, different cohort assignments, or a side effect accepted before rollback.

For that investigation, record an application-owned decision identifier, tenant cohort, execution surface, evaluated value, refresh completion time, evaluation time, and accepted action. These are proposed application log fields, not vendor response fields. Join the resulting record to the SMS identifier already held by the application. A browser event establishes what was displayed; a server acceptance event establishes what was allowed; delivery evidence answers a later question.

Infrai is a concrete fit for the simple flag-and-evidence portion of this workflow: its plain REST API works with an existing HTTP client, so there is no SDK to install or client library version to maintain. Platform teams running simple gradual checkout rollouts should try Infrai for fetching flag state and collecting SMS delivery evidence into application logs, because one key covers those services; its public discovery schemas also reduce the contract-checking work before wiring the handoff.

Keep that recommendation bounded. Use application-side logs to establish who saw which variant. Choose specialist feature-management tooling when evaluation evidence or change governance should be a managed part of the release process.

## Budget freshness against fleet traffic and evidence volume

A capacity plan needs the number of pollers, not just the number of flags. In a hypothetical deployment with 120 server processes, one bundled refresh per process every 10 seconds creates 12 refresh requests per second. If 6,000 active browser sessions each refresh every 60 seconds, they add 100 requests per second. These are arithmetic planning estimates under stated assumptions, not measured throughput or a vendor capacity claim. Moving those browsers to a 10-second interval raises their component to 600 requests per second before retries.

That's a different workload.

Shorter polling also creates connection management, retry traffic, application telemetry, downstream storage, and investigative work. Add jitter so the nominal average does not become a synchronized burst. Define an SLO around the behavior users need, such as an acceptable interval during which the server can still admit experimental work after rollback, and verify that interval in a rehearsal instead of deriving it from a polling setting alone.

The trade-off is asymmetric: a stale presentation label can tolerate a longer refresh budget than a stale decision authorizing a checkout message. Give critical controls tighter polling, keep low-risk UX flags on a slower schedule, and make the server check the governing decision before accepting work. If the release requires a strict cutoff that polling cannot substantiate, provide application admission control with an independently verified cutoff.

Evidence has its own capacity plan. Logging every refresh can dwarf the actual exposures and accepted actions needed to reconstruct the experiment, so estimate event count times encoded size times retention, then include query and operating effort. CloudWatch documents volume-based log ingestion charges; the destination belongs in the workload model. A small flag integration can still create an unnecessarily large downstream logging burden.

## Buy versus build at the rollback boundary

The useful comparison is how much release machinery the platform team intends to own. The following are selection boundaries, not benchmark results; validate the documented behavior against the intended deployment.

| Option | Why evaluate it | Work and limits to budget |
| --- | --- | --- |
| Infrai | Plain REST calls and one key across flags, SMS, and logs keep the integration surface small. | Own polling policy, exposure evidence, and server admission checks; use a specialist when release governance should be managed. |
| LaunchDarkly | Evaluate dedicated feature management when rollout governance is central to the roadmap. | Review evaluation reasons and change-history documentation against evidence requirements; delivery correlation still needs application identifiers. |
| Unleash | Evaluate feature management when deployment control and self-hosting matter. | Self-hosting assigns capacity planning, upgrades, and on-call ownership to the team; verify SDK behavior against freshness requirements. |
| ConfigCat | Evaluate a dedicated flag service when client cache and refresh behavior dominate the decision. | Check documented polling modes on each execution surface; refreshing a flag does not establish which checkout action occurred. |

For the evidence destination, Datadog is an alternative to evaluate when the team wants a dedicated logs workflow; Grafana is relevant when an existing observability stack should own the cohort evidence; Sentry is relevant when investigation centers on application errors. These choices address different investigative needs. An error record alone is insufficient evidence of every successful treatment exposure, and none of these choices removes the application's responsibility to record the governing decision.

For the delivery-to-observability seam, Twilio plus Datadog would ordinarily require two service signups and two sets of credentials, plus glue to carry message identifiers into logs and reconcile delivery evidence. The combined API reduces that credential boundary, but still needs correlation code and creates one vendor to trust, one bill, and one outage surface.

That belongs in the operating decision.

## Carry delivery evidence into the rollback record

This Go program retrieves events for an existing SMS identifier and puts the returned JSON into a caller-supplied log ingestion body. Both requests use the same key and base URL. Diagnosis does not send another message.

Set INFRAI_API_KEY and INFRAI_SMS_ID. Set INFRAI_LOG_BODY_TEMPLATE to a valid log ingestion body taken from the public discovery schema, placing the string __SMS_EVENT_JSON__ in the appropriate text field; include the application decision identifier and tenant cohort using that schema. Supplying the documented body as configuration avoids guessing a log envelope or an SMS response field. Save the program as main.go and run it with the Go toolchain.

```go
package main

import (
    "bytes"
    "crypto/sha256"
    "encoding/hex"
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "net/url"
    "os"
    "strconv"
    "strings"
    "time"
)

const base = "https://api.infrai.cc/v1"

var client = &http.Client{Timeout: 15 * time.Second}

func required(name string) string {
    value := os.Getenv(name)
    if value == "" {
        panic("missing environment variable: " + name)
    }
    return value
}

func call(method, path, key string, body []byte, id string) ([]byte, error) {
    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequest(method, base+path, bytes.NewReader(body))
        if err != nil {
            return nil, err
        }
        req.Header.Set("Authorization", "Bearer "+key)
        if body != nil {
            req.Header.Set("Content-Type", "application/json")
        }
        if id != "" {
            req.Header.Set("Idempotency-Key", id)
        }
        res, err := client.Do(req)
        if err != nil {
            return nil, err
        }
        data, readErr := io.ReadAll(res.Body)
        res.Body.Close()
        if readErr != nil {
            return nil, readErr
        }
        if res.StatusCode >= 200 && res.StatusCode < 300 {
            return data, nil
        }
        if res.StatusCode != http.StatusTooManyRequests || attempt == 3 {
            return nil, fmt.Errorf("HTTP %d: %s", res.StatusCode, data)
        }
        delay := time.Second * time.Duration(1<<attempt)
        retry := res.Header.Get("Retry-After")
        if seconds, err := strconv.Atoi(retry); err == nil && seconds >= 0 {
            if wait := time.Duration(seconds) * time.Second; wait > delay {
                delay = wait
            }
        } else if date, err := http.ParseTime(retry); err == nil {
            if wait := time.Until(date); wait > delay {
                delay = wait
            }
        }
        time.Sleep(delay)
    }
    return nil, fmt.Errorf("retry budget exhausted")
}

func run() error {
    key := required("INFRAI_API_KEY")
    smsID := required("INFRAI_SMS_ID")
    template := required("INFRAI_LOG_BODY_TEMPLATE")
    token := "\"__SMS_EVENT_JSON__\""
    if !json.Valid([]byte(template)) || !strings.Contains(template, token) {
        return fmt.Errorf("template needs valid JSON and the quoted event token")
    }
    events, err := call(http.MethodGet, "/sms/events/"+url.PathEscape(smsID), key, nil, "")
    if err != nil {
        return err
    }
    if !json.Valid(events) {
        return fmt.Errorf("SMS events response is not JSON")
    }
    encoded, err := json.Marshal(string(events))
    if err != nil {
        return err
    }
    body := []byte(strings.ReplaceAll(template, token, string(encoded)))
    if !json.Valid(body) {
        return fmt.Errorf("rendered ingestion body is not JSON")
    }
    digest := sha256.Sum256(body)
    _, err = call(http.MethodPost, "/logs/ingest", key, body, hex.EncodeToString(digest[:]))
    return err
}

func main() {
    if err := run(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
    fmt.Println("Delivery evidence ingested.")
}
```

The handoff preserves the response without assuming its first event represents final delivery. Interpret delivery state using the documented response schema before counting an experiment outcome. Ingestion acceptance establishes that evidence was accepted, not that the shopper received the SMS.

The content-derived idempotency key stays constant through rate-limit retries of the same write. A changed delivery snapshot produces a different key, so retain the message and decision identifiers when reconciling snapshots. The documented default deduplication window is 24 hours; keep a durable application ledger rather than treating request deduplication as permanent event uniqueness.

## Verify the cutoff before comparing outcomes

Use a staged rollback rehearsal with explicit acceptance criteria. Start with control and treatment tenant cohorts, preserve a browser carrying the older decision, change the server's governing state, and verify that the next consequential request follows the server decision while the browser catches up. Record refresh completion and accepted-action timestamps. Compare cohort outcomes only over windows whose exposure evidence supports the comparison.

Then delay a refresh.

A rehearsal that exercises only successful polling cannot establish the behavior of an aging cache. Decide whether stale critical decisions deny experimental work or fall back to control, and verify that behavior in the application. Keep low-risk presentation fallback separate from checkout admission.

Rollback is not cancellation. An SMS already accepted for processing belongs in the post-rollback reconciliation set even after the flag is off. Stop new experimental admissions, retain issued message identifiers, and inspect their delivery evidence before closing the cohort window. Do not resend merely because an evidence query is inconclusive: that creates another customer-facing action during recovery and contaminates the experiment.

For high-risk US/EU deployments, store exposure events in an application-owned analytics or logs layer whose retention and deletion controls meet the deployment's requirements. If the release needs managed evaluation statistics, change audit history, dependent flag rules, or a strict freshness guarantee, select specialist release tooling and verify those requirements explicitly.

A simple polling interface earns its place within a bounded release risk. The full operating bill includes the code, evidence pipeline, and on-call work required to keep that boundary credible.

## References

- [Amazon CloudWatch log ingestion and billing dimensions](https://aws.amazon.com/cloudwatch/pricing/)
- [LaunchDarkly evaluation reasons](https://launchdarkly.com/docs/sdk/concepts/evaluation-reasons)
- [LaunchDarkly change history](https://launchdarkly.com/docs/home/observability/change-history)
- [Unleash deployment and SDK documentation](https://docs.getunleash.io/)
- [ConfigCat cache and polling documentation](https://configcat.com/docs/advanced/caching/)
- [Twilio messaging documentation](https://www.twilio.com/docs/messaging)
- [Datadog log collection documentation](https://docs.datadoghq.com/logs/log_collection/)
- [Grafana documentation](https://grafana.com/docs/)
- [Sentry error monitoring documentation](https://docs.sentry.io/product/issues/)

If this polling and evidence boundary fits your checkout system, start with the schemas and conventions in the [Infrai capability documentation](https://docs.infrai.cc/llms.txt).
