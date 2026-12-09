# Shipment Incident Evidence: Preserving Correlation Across Structured HTTP Log Transport

A custom HTTP logger transport should retain structured shipment evidence where a customer request becomes asynchronous work, and acknowledge delivery only after the backend has accepted responsibility for that evidence. That is the decision rule for a logging pipeline whose job is to reconstruct a customer incident. A searchable success message is insufficient if it cannot be connected to the delivery attempt the customer is asking about.

TL;DR: For a NestJS logger custom transport, normalize each call into a structured event, attach a request correlation ID before enqueueing, and send bounded batches over HTTP to a backend API. Preserve a separate event ID across retries. Define what backend acknowledgment means, measure missing evidence, and test reconstruction across asynchronous shipment processing before expanding the rollout.

Keep the evidence.

## What must survive a shipment request becoming background work?

Consider an illustrative logistics workflow: an API accepts a delivery-address change, a worker evaluates it, and a later dispatch step applies or rejects it. These are design examples, not observations from a production incident. The reconstruction question is concrete: which request caused this decision for this shipment, under which deployed revision, and what evidence shows the outcome? A request identifier attached only to the first process cannot answer that question once a queue separates the request from the decision.

Use an explicit event contract. A useful starting point has `event_id`, `correlation_id`, `shipment_ref`, `stage`, `outcome`, `service`, `revision`, and `occurred_at`; add `caused_by_event_id` when the workflow needs to distinguish retries or branches. Treat `shipment_ref` as an opaque internal lookup reference. Do not copy an address, recipient name, authorization header, or request body into a generic log message merely because it is available to the logger.

Identity has boundaries.

The correlation ID groups activity associated with the request. The event ID identifies one recorded observation and stays unchanged when that observation is retransmitted; a new execution attempt should produce a new observation, with its own event ID and an explicit relationship to the earlier attempt. A shipment reference answers a different question again: it supports investigation of multiple requests concerning the same shipment. Collapsing all three into one string makes deduplication and customer-history lookup compete for the same meaning.

At the application boundary, validate incoming correlation metadata against a documented length and character policy, or create a fresh identifier, and carry the accepted value into the background message explicitly. Capture it when building the event. A transport worker that tries to recover request context after the request has completed is already looking in the wrong place. For parallel requests, verification must prove that the logger never attaches one customer's context to another customer's event.

Timestamps help investigation, but this design should not depend on timestamps alone to establish causality. Record the relationship between stages directly. An investigator needs to distinguish an absent decision from an event that arrived late.

## How should a custom logger transport send structured shipment logs over HTTP?

For a NestJS application, keep the logger adapter responsible for converting application logging calls into the contract, and keep HTTP delivery behind a separate transport interface. This is an implementation boundary, not a claim that a framework logger already supplies a durable delivery queue. Register the adapter through the application's logger configuration, map the levels your application uses, normalize errors into approved fields, and ensure framework-originated calls without request context are valid service events rather than shipment events with invented correlation values.

The adapter should enqueue a completed record and return according to a documented overload policy. It shouldn't make every customer request wait for an HTTP round trip. That separation creates a trade-off: an in-memory queue can lose pending events when its process exits. If the incident-reconstruction requirement cannot tolerate that loss for shipment decisions, provide durable local buffering or record the decision evidence with the business transaction and export it afterward. Neither choice makes a generic logger an audit ledger by declaration.

Bound the queue.

Define limits in bytes as well as event count, maximum event size, batch size, request timeout, retry age, and shutdown drain time. Decide which events may be dropped under overload and which must take a different persistence path. Avoid reporting exporter failures through the same exporter: a rejected batch must not generate another batch of transport-error logs indefinitely. Use an independent diagnostic path and aggregate counters for those failures.

Here is a planning example, not a benchmark or a recommended default: at an assumed 200 events per second and 800 serialized bytes per event, 60 seconds of buffering requires 9,600,000 bytes of payload storage. That excludes object overhead, indexes, retries, and persistence metadata. Multiply by the number of simultaneously disconnected replicas before sizing the receiving tier, then test the recovery burst while normal shipment traffic continues. Average ingestion rate is a poor capacity target for the moment connectivity returns.

Prometheus instrumentation guidance warns about label cardinality. Apply that boundary here: put shipment references, event IDs, and correlation IDs in the evidence records, while keeping metric dimensions limited to controlled values such as stage, outcome, and service. Otherwise the instrumentation intended to reveal queue pressure becomes another capacity problem.

## Make HTTP acknowledgment mean something precise

The following Go example implements the receiving side of the contract so the transport boundary is inspectable without depending on a particular logging package. It accepts one event per request. A batch protocol would additionally need a defined response for partial acceptance; don't infer that every event was retained merely because an outer request succeeded. The application adapter sends JSON to an authenticated backend endpoint configured by the operator.

```go
package evidence

import (
    "context"
    "encoding/json"
    "io"
    "net/http"
)

type Event struct {
    EventID       string `json:"event_id"`
    CorrelationID string `json:"correlation_id"`
    ShipmentRef   string `json:"shipment_ref"`
    Stage         string `json:"stage"`
    Outcome       string `json:"outcome"`
    Service       string `json:"service"`
    Revision      string `json:"revision"`
    OccurredAt    string `json:"occurred_at"`
}

// Accept must durably retain an event before returning nil.
// Repeating an identical event ID must not create another logical event.
// Reusing an event ID with different content must return an error.
type Store interface {
    Accept(context.Context, Event) error
}

// Mount behind authentication, TLS, and server timeouts.
// valid applies the deployment's field, timestamp, and identifier policies.
func Handler(store Store, valid func(Event) bool) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        if r.Method != http.MethodPost {
            w.Header().Set("Allow", http.MethodPost)
            http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
            return
        }
        r.Body = http.MaxBytesReader(w, r.Body, 16*1024)
        defer r.Body.Close()
        dec := json.NewDecoder(r.Body)
        dec.DisallowUnknownFields()
        var event Event
        if err := dec.Decode(&event); err != nil {
            http.Error(w, "invalid event", http.StatusBadRequest)
            return
        }
        var extra any
        if err := dec.Decode(&extra); err != io.EOF || !valid(event) {
            http.Error(w, "invalid event", http.StatusBadRequest)
            return
        }
        if err := store.Accept(r.Context(), event); err != nil {
            http.Error(w, "event not accepted", http.StatusServiceUnavailable)
            return
        }
        w.WriteHeader(http.StatusNoContent)
    })
}
```

The 16 KiB limit is an illustrative receiver policy, not a platform limit. The validator and durable store are required integration points: supply them before using this handler. Authentication, encryption, access control, and server timeouts belong around it. Returning a generic rejection avoids echoing shipment data or persistence errors into the response. A production protocol can distinguish validation, size, and transient storage failures more precisely so the sender can classify them.

A successful response here means the store accepted the event under its durability contract. It doesn't promise that a search index has already refreshed. Name those milestones separately, because an SLO for ingestion can be green while the evidence is still unavailable to an investigator.

On the sender, classify failures against the agreed protocol: invalid events need correction or quarantine; temporary delivery failures can enter bounded retry with backoff and jitter. If the receiver persists an event but the response is lost, resending the same event ID must be safe. Duplicate suppression requires a retention horizon at least as long as the allowed replay window. A retry loop without that agreement can inflate the apparent number of shipment decisions.

## Choose ownership around the reconstruction obligation

The buy-versus-build discussion should start with evidence availability and on-call ownership. Unit ingestion price doesn't tell a platform lead who will recover a full spool during a shipment peak, validate a replay, or explain why retained events are not yet searchable. Require a demonstration of those behaviors with the same event contract regardless of who operates storage.

| Decision | Managed ingestion and storage | Team-operated ingestion and storage |
| --- | --- | --- |
| Buffer exhaustion | Verify the service's acceptance boundary; own producer overload behavior | Own receiver capacity, producer overload, and recovery |
| Incident lookup | Verify access, export, and retrieval delay against the investigation target | Build and operate indexing, access, and retrieval checks |
| Replay | Verify duplicate handling and the supported replay window | Implement and maintain the replay and deduplication contract |
| Retention and deletion | Verify contractual controls across retained copies | Operate deletion across queues, stores, indexes, and backups |
| Migration | Test exporting evidence with identifiers intact | Maintain portable records and test restoration elsewhere |

These are evaluation questions, not guarantees about either operating model. A small platform team may accept a narrower customization surface to reduce storage operations, while a team with specific retention controls may accept more operational work. The decision is defensible only if the owner can demonstrate reconstruction under the expected failure conditions.

Retention also has a privacy boundary. GDPR Article 17 establishes a right to erasure with conditions and exceptions; it does not supply a universal logging retention duration. Have the responsible privacy and legal owners determine applicable obligations, then implement the approved policy across every evidence copy. Opaque references reduce unnecessary exposure, but they don't automatically make linkable records anonymous.

## Verify reconstruction, then rehearse rollback

Before rollout, define the SLO in terms the investigator needs: the proportion of eligible shipment decisions whose complete evidence becomes retrievable within an agreed interval. Choose the interval and objective from the support workflow and actual capacity measurements. Track acceptance, rejection, queue age, intentional drops, and search availability separately so a healthy HTTP endpoint cannot conceal missing decision records.

Exercise one synthetic shipment through address-change acceptance, worker processing, and dispatch decision. Retrieve its records by shipment reference, follow the correlation ID, and account for the expected stages. Then run overlapping synthetic requests with distinct identifiers. The second exercise tests context isolation; a successful single-request demonstration does not. Keep synthetic references distinguishable from customer data.

Failure injection should cover a lost acknowledgment after persistence, an unreachable receiver, a full producer queue, a restart with pending events, malformed input, and a slow search index. For each case, check the chosen overload behavior and the evidence that remains. Replay must preserve event IDs, while an actual repeated business operation must remain distinguishable from a retransmitted log record. Observe recovery throughput as well as steady ingestion.

Roll out to a limited cohort and compare reconstruction results with the existing evidence path before increasing exposure. Roll back the exporter change if it blocks the customer request path, mixes request identifiers, or exceeds the agreed missing-evidence budget. Keep buffered records subject to the same retention policy during rollback, preserve their IDs for controlled replay, and verify that the prior path still records the required decisions.

A rollback is complete when the investigator can reconstruct the shipment again. An exporter process that merely starts successfully has not demonstrated that outcome.

## References

- Prometheus instrumentation best practices, including label cardinality: https://prometheus.io/docs/practices/instrumentation/
- GDPR Article 17, right to erasure and applicable conditions: https://gdpr-info.eu/art-17-gdpr/
