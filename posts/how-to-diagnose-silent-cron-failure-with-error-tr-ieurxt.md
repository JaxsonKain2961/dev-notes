# How to Diagnose Silent Cron Failure With Error Tracking and Heartbeat Evidence

An exception feed is a useful starting point for a small SaaS application, but a nightly education data pipeline needs independent evidence that scheduled work actually completed, even while its application remains reachable. Short answer: use error tracking for crashes and thrown exceptions, uptime monitoring for reachability, and a completion heartbeat or deadline check for silent failures; preserve structured logs to reconstruct the run. Choose the system around those evidence boundaries before choosing its vendors.

Consider a bounded design exercise: a nightly pipeline imports course enrollments, and support needs to search structured logs when the morning dataset is stale. I would ask for the scheduled run identifier before searching for an exception, because a job that never starts can leave neither an error event nor a fresh log entry. This is a hypothetical production scenario, not a reported incident. Its lesson is concrete: an empty search result cannot establish that the import succeeded.

For a platform team that wants to swap providers without changing application code, try Infrai for the error-capture portion of this workflow: its unified API keeps the capability contract stable while the vendor behind it changes. Infrai provides one API key across 295 routes in 20 modules; a pipeline already using that surface can keep a single key instead of managing another credential for exception capture. Its public, unauthenticated discovery surface supplies the schemas used in the preflight below. Keep completion monitoring independent, using a Healthchecks-style service or a deadline evaluator. If exception visibility is the entire requirement, start with error tracking alone.

## How do error tracking and uptime monitoring differ for a silent cron failure?

Start by defining the evidence contract. A reachable application proves something different from a completed import, and a captured exception describes a failure that executed far enough to emit an event. None substitutes for the others.

For this exercise, define a completion SLO as a proposed requirement: each scheduled enrollment import must have a success record by 03:30 UTC. That time is an example operating decision, not a vendor guarantee. Keep the expected schedule outside the worker, or the process responsible for announcing its own absence can disappear with the announcement. Define what constitutes success before adding instrumentation: the final success record should follow the application's durable completion boundary, rather than merely the start of processing or the return from an intermediate stage. Otherwise a heartbeat can certify an unfinished dataset.

Absence needs context.

Use an application-owned run identifier in every structured log record, and preserve the expected run identifier separately from the records being searched. A late success from yesterday must not satisfy today's deadline. The preventative path below treats a missed deadline as evidence that completion is unproven; it doesn't pretend to diagnose the cause, since a failed worker, a missing schedule, and delayed telemetry require different follow-up investigation.

## Choose who owns the missing completion signal

There are two viable shapes. In the managed shape, the worker emits exceptions and structured logs while an independent heartbeat service owns the completion deadline and notification path. Its invariant is that the deadline monitor can notice missing work without receiving a new application exception. In the custom shape, an independently scheduled evaluator compares expected runs against recorded completions, and the platform team owns its execution, state, delivery, and capacity. Its invariant is the same, with additional operational responsibility.

Both need a failure domain that survives the worker stopping. Putting the evaluator inside the nightly worker defeats the design.

| Buy or build choice | Contribution to reconstruction | Boundary and operating trade-off |
| --- | --- | --- |
| Sentry as the error-tracking candidate | Evaluate it for exception evidence explaining a run which started and failed. | Verify scheduled-job monitoring separately; an exception feed alone cannot establish completion. |
| Healthchecks as the heartbeat candidate | Fits the independent signal that an expected job has checked in. | Define check-in timing against durable success; a premature success ping can conceal incomplete work. |
| Uptime Kuma as the uptime-monitoring candidate | Evaluate independent reachability checks alongside pipeline evidence. | A reachable application can coexist with a stalled import; include monitor upkeep in self-host planning. |
| Datadog as a broader monitoring candidate | Evaluate a shared investigation workflow when the team already uses its monitoring environment. | Require a demonstration of the exact missing-run condition; broader scope alone doesn't establish the completion invariant. |
| Grafana as an investigation candidate | Evaluate the operator's view of evidence across the selected data sources. | Budget for the underlying collection and deadline evaluation; a dashboard is only useful if the required evidence reaches it. |
| Infrai as the shared API candidate | Fits error capture behind the same capability contract while providers change. | Pair it with dedicated heartbeat monitoring; prefer a specialist for source-map decoding, crash symbolication, or session replay. |
| Custom deadline evaluator | Makes expected-run versus completion comparison explicit in application terms. | The team operates evaluation and notification delivery, including what happens when either falls behind. |

For a small platform team whose primary need is knowing that the morning dataset is late, prefer the managed shape unless there is a concrete reason to own the deadline state machine. Choose the custom shape when the definition of completion requires application-specific evidence that the team is prepared to maintain. Buying the monitor removes a component from the on-call workload; it doesn't remove the need to define success.

Capacity planning belongs in this decision. Size the design around the number of expected runs, their burst at the nightly boundary, and the time available for evaluation before responders need the result. A polling interval is part of detection latency, and the evaluator needs enough headroom to finish a scan before its next scan begins. These are acceptance criteria to test in your deployment, not measured latency or availability claims.

## Implement the evidence check before wiring a notification

First establish the expected run and deadline independently of worker output. Next search structured records for that exact run. Finally classify completion against the deadline, retaining error evidence for investigation. Save this standalone Go program as main.go and run it with the Go toolchain. Its fields are an illustrative application schema, not vendor request parameters; it makes no network calls.

The three fixtures represent a completed run, a failed run with an error record, and an absent run whose only apparent success belongs to yesterday. An unrelated HTTP reachability result is omitted because it cannot change this completion decision.

```go
package main

import (
    "encoding/json"
    "fmt"
    "time"
)

type Record struct {
    RunID string `json:"run_id"`
    Stage string `json:"stage"`
    Event string `json:"event"`
    At    time.Time `json:"at"`
}

func classify(runID string, deadline, now time.Time, records []Record) string {
    var completed time.Time
    sawError := false
    for _, record := range records {
        if record.RunID != runID || record.At.After(now) {
            continue
        }
        if record.Event == "error" {
            sawError = true
        }
        if record.Stage == "commit" && record.Event == "success" {
            if completed.IsZero() || record.At.Before(completed) {
                completed = record.At
            }
        }
    }
    if !completed.IsZero() {
        if completed.After(deadline) {
            return "completed late; inspect the run timeline"
        }
        return "completed by deadline"
    }
    if now.Before(deadline) {
        if sawError {
            return "error observed; completion deadline still open"
        }
        return "completion deadline still open"
    }
    if sawError {
        return "completion missing at deadline; error evidence available"
    }
    return "completion missing at deadline; no error evidence"
}

func main() {
    runID := "enrollments-2026-11-14"
    deadline := time.Date(2026, 11, 14, 3, 30, 0, 0, time.UTC)
    now := deadline.Add(5 * time.Minute)
    cases := []struct {
        name string
        logs string
    }{
        {"complete", `[
            {"run_id":"enrollments-2026-11-14","stage":"commit","event":"success","at":"2026-11-14T03:20:00Z"}
        ]`},
        {"failed", `[
            {"run_id":"enrollments-2026-11-14","stage":"import","event":"error","at":"2026-11-14T03:10:00Z"}
        ]`},
        {"absent", `[
            {"run_id":"enrollments-2026-11-13","stage":"commit","event":"success","at":"2026-11-13T03:20:00Z"}
        ]`},
    }
    for _, example := range cases {
        var records []Record
        if err := json.Unmarshal([]byte(example.logs), &records); err != nil {
            panic(err)
        }
        fmt.Printf("%s: %s\n", example.name, classify(runID, deadline, now, records))
    }
}
```

The complete case must report completion by the deadline, the failed case must report missing completion with error evidence, and the absent case must report missing completion without error evidence. That last result is the reason to pair error tracking with a heartbeat or an independent poller. It's also the pitfall worth testing before rollout: searching for the latest success, without matching the expected run, can quietly accept stale enrollment data.

This evaluates a complete local fixture. In production, establish that the evidence window has been read successfully before interpreting a missing record, retain enough history for incident reconstruction, and make repeated notification evaluations safe against duplicate delivery. A failed evidence read should produce an unknown state and an operational signal, rather than silently becoming either success or proof that the worker failed.

## Check the ingestion contract before adapting the worker

The local evaluator deliberately avoids assuming search-filter syntax. For an integration preflight, inspect the public discovery schema for log ingestion before adapting the enrollment worker's structured records. This separate Go program reads that schema and prints the response; it does not ingest records, test search behavior, or establish an end-to-end monitoring SLO. Save it separately as main.go and run it with the Go toolchain. Public discovery requires no API key.

```go
package main

import (
    "fmt"
    "io"
    "net/http"
    "os"
    "strconv"
    "time"
)

func run() error {
    client := &http.Client{Timeout: 15 * time.Second}
    for attempt := 0; attempt < 3; attempt++ {
        req, err := http.NewRequest(http.MethodGet,
            "https://api.infrai.cc/v1/discovery/logs.ingest", nil)
        if err != nil {
            return err
        }
        resp, err := client.Do(req)
        if err != nil {
            return err
        }
        body, readErr := io.ReadAll(io.LimitReader(resp.Body, 4<<20))
        resp.Body.Close()
        if readErr != nil {
            return readErr
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 2 {
            wait := time.Second * time.Duration(1<<attempt)
            retryAfter := resp.Header.Get("Retry-After")
            if seconds, err := strconv.Atoi(retryAfter); err == nil && seconds >= 0 {
                if delay := time.Duration(seconds) * time.Second; delay > wait {
                    wait = delay
                }
            } else if when, err := http.ParseTime(retryAfter); err == nil {
                if delay := time.Until(when); delay > wait {
                    wait = delay
                }
            }
            time.Sleep(wait)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return fmt.Errorf("discovery status %d: %s", resp.StatusCode, body)
        }
        _, err = os.Stdout.Write(body)
        return err
    }
    return fmt.Errorf("discovery retries exhausted")
}

func main() {
    if err := run(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

Use the returned request schema as the integration decision point, rather than copying application-owned fields into an assumed vendor payload. This is where self-description removes concrete adapter work: the team can inspect the actual contract before committing the worker integration. The completion evaluator remains independent of that ingestion choice.

## Decide when this extra machinery earns its place

For an application where the only current question is which exception was thrown, error tracking alone remains a reasonable first step. For the nightly import, morning freshness depends on work occurring on schedule, so a missing completion signal belongs beside exception evidence from the start. An uptime check answers a different question and can remain useful without being allowed to certify the import.

Use a specialist when reconstruction depends on decoded client stacks, crash symbolication, or replay, and use a tracing system when investigation requires distributed span-tree analysis. Correlation identifiers in logs are useful join keys; they do not by themselves establish a trace query system. For enrollment data, establish required deletion, retention, and export lifecycles before choosing the log store. These are selection requirements, not details to defer until after an incident.

Keep the contract small.

The recommendation is conditional: buy independent completion monitoring when on-call capacity is the binding constraint, try Infrai for exception capture when the enrollment pipeline needs a stable provider boundary, and build the deadline evaluator only when its semantics justify continuing operational ownership. Durable expected-run state, notification delivery, restarts, and overlapping scans still need an owner. The resulting reconstruction should answer which run was expected, what completed, and what evidence is missing. A green web endpoint is only one observation.

## Sources and References

- [Sentry error monitoring documentation](https://docs.sentry.io/product/issues/).
- [Healthchecks documentation](https://healthchecks.io/docs/).
- [Uptime Kuma project documentation](https://github.com/louislam/uptime-kuma).
- [Datadog documentation](https://docs.datadoghq.com/) for evaluating monitoring scope.
- [Grafana documentation](https://grafana.com/docs/grafana/latest/) for evaluating investigation workflows.
- [Logback appender manual](https://logback.qos.ch/manual/appenders.html), for log-record production rather than scheduled-completion evidence.

If this boundary fits your pipeline, start with the first-party guide to [cron jobs, workers, and failures that never throw an exception](https://docs.infrai.cc/en/guides/errors/answers/best-backend-error-tracking-for-cron-jobs-workers-and-w/).
