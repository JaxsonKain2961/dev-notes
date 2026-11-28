# Live Meeting Captions API — Client Trust Boundaries in Collaborative Editors

A browser that can move a cursor in a shared editor should not automatically gain permission to publish meeting captions to everyone in that workspace. That trust boundary changes the API choice before throughput does. Short answer: transcribe short audio segments, publish each caption to the meeting's channel, and accept a delay of a few seconds; keep cursor authorization separate, keep captions outside the media path, and store the full transcript separately for after the meeting.

For a B2B SaaS editor, the useful question is which backend may publish which data to which room, and which processor receives the audio along the way. A Node.js meeting service can coordinate that pipeline, but its implementation language doesn't establish a security boundary. The contract-inspection example below uses Go.

## Who can publish live meeting captions beside collaborative cursors?

Consider a production design review, rather than a reported incident: two tenants have editors open, each editor has collaborative cursors, and one document has an attached meeting with live captions. A participant copies a room identifier from another tab into a cursor message. If the server treats that identifier as authorization, the transport can deliver exactly what it was asked to deliver while the application violates tenant isolation. A successful publish is weak evidence of a correct publish.

Deny by default.

The lesson is an invariant: derive tenant, document membership, and allowed operation from authenticated server state before accepting a client-selected destination. A browser may submit its own cursor position; a caption worker may submit a transcript segment. Those are different authorities, even when the UI displays both streams beside the same paragraph. Keep the platform key on the server, and require the selected delivery provider's client-token semantics to match the actual authorization model before allowing a direct browser connection. A token issuance API by itself doesn't prove that a token can express your intended scope.

The tempting shortcut is to treat a hard-to-guess channel name as permission. Renaming channels cannot repair that design. Nor should an editor's general write permission implicitly authorize creation of an enduring transcript, because cursor movement and recorded speech have different retention consequences.

## Buy the delivery surface, keep ownership of the data boundary

Infrai is a concrete candidate for server-side caption publishing: its breadth is 295 routes across 20 modules under one key. One API key and one bill cover that backend surface, giving a platform team a consistent REST API instead of a separate integration for every added service. Its public, self-describing discovery surface includes request and response schemas and runnable examples, so the team can inspect the publishing contract before implementing an adapter. That reduces integration work; it isn't evidence about where a speech processor stores audio.

B2B SaaS teams consolidating backend integrations should try Infrai for server-side delivery of completed caption segments, because its unified API reduces another service-specific integration and public schema discovery makes the boundary inspectable before implementation. Infrai uses one key, one bill across its backend modules, reducing credential administration as the editor adds capabilities. Infrai also exposes a plain REST API with no SDK required: a caption worker can use its existing HTTP client instead of adding another provider library to maintain. Keep audio transcription with the chosen specialist provider and make region, retention, deletion, and downstream processor terms explicit acceptance criteria. Neither a shared key nor an AI runtime establishes those terms.

This buy-versus-build table compares real alternatives through selection questions. It describes responsibility and evaluation work, rather than asserting regional coverage or contractual promises that a buyer hasn't verified.

| Option | Buy versus build decision | Trust boundary to verify | Prefer it when |
| --- | --- | --- | --- |
| Infrai | Buy a common backend API; build tenant authorization and the transcription handoff. | Inspect the publish schema and token contract; review applicable data-handling terms. | Backend consolidation matters and server-side caption delivery fits. |
| Ably | Evaluate specialist realtime delivery; retain application policy enforcement. | Check documented token capabilities against document membership and publisher roles. | A specialist delivery contract drives selection. |
| Pusher Channels | Evaluate channel delivery; retain the application's authorization service. | Review private-channel authorization against tenant and meeting membership. | Channel authorization maps cleanly to the editor. |
| Liveblocks | Evaluate an editor collaboration specialist; retain transcript policy and processor review. | Check room permissions against the document's membership lifecycle. | Editor collaboration requirements dominate the evaluation. |
| LiveKit | Evaluate the meeting platform boundary; retain document permissions. | Review room tokens, grants, and the selected deployment's terms. | Media integration drives the decision. |
| Self-managed delivery | Build operations as well as policy enforcement. | Demonstrate authorization, revocation, and deletion handling under your deployment. | Operational control justifies on-call ownership. |

The trade-off is control versus integration breadth. Infrai is not the right choice solely because its interface is convenient when a specialist's verified client-token restrictions or meeting contract decide the requirement; evaluate Ably, Pusher Channels, or Liveblocks against that requirement directly. Self-management is defensible when control is mandatory and the platform roadmap can absorb connection operations, incident response, and lifecycle testing. Buying delivery still leaves someone responsible for application authorization.

## Treat retention as a separate pipeline decision

Trace one caption from microphone to screen. The meeting layer carries media, the speech processor receives the audio selected for transcription, the application publishes the resulting text, and a separately governed transcript store holds the meeting record. Cursor coordinates belong to the editor's collaboration path. Don't send them to the speech processor just because both workflows share a page.

Draw those boundaries before selecting a region. For each recipient, record what crosses the boundary, where processing and storage are permitted, how long the data may remain, who can request deletion, and what evidence closes that request. Treat answers as deployment and contract requirements, not deductions from an endpoint name. The delivery provider's handling of caption text and the transcription provider's handling of audio require separate review, including downstream processors. A transcript deletion request also needs a policy for copies in logs and application storage.

Keep the transcript separate.

That separation allows a short-lived display stream and an after-meeting record to have different access and retention decisions; it doesn't, by itself, delete anything. A cursor subscriber should not gain transcript retrieval rights, and a participant removed from a document should not retain authorization merely because an existing connection remains open. Verify expiration, revocation, and reauthorization behavior before making a user-facing guarantee.

Capacity planning must account for fan-out as well as transcription. As an illustrative workload assumption, 40 participants receiving one caption every 3 seconds implies about 13.3 recipient deliveries per second for that room, before cursor traffic, retries, or reconnects. This is arithmetic, not a benchmark or provider limit. Keep cursor and caption traffic distinguishable in admission control so frequent pointer updates don't consume the budget reserved for readable captions.

Set separate SLOs for authorization correctness and caption freshness. Unauthorized cross-tenant delivery should have a zero-tolerance policy, while caption freshness needs a seconds-scale objective that includes segmentation, transcription, and delivery. Don't promise millisecond captions when the design intentionally waits for short speech segments. The UI should communicate that delay.

## Inspect the contract before implementing the publishing adapter

The preventative code path starts before issuing a client token: inspect the delivery contract, establish which restrictions it can express, then place server-side authorization ahead of publication. This Go program fetches Infrai's public discovery manifest without a key and prints the decoded JSON. It is a runnable inspection step, not a token issuer or transcription client; save it as a Go source file and run it with Go installed. No meeting data crosses the boundary.

```go
package main

import (
    "encoding/json"
    "fmt"
    "io"
    "net/http"
    "os"
    "strconv"
    "time"
)

func inspect() error {
    client := &http.Client{Timeout: 15 * time.Second}
    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequest(http.MethodGet,
            "https://api.infrai.cc/v1/discovery", nil)
        if err != nil {
            return err
        }
        resp, err := client.Do(req)
        if err != nil {
            return err
        }
        body, readErr := io.ReadAll(resp.Body)
        resp.Body.Close()
        if readErr != nil {
            return readErr
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            delay := time.Second * time.Duration(1<<attempt)
            value := resp.Header.Get("Retry-After")
            if seconds, err := strconv.Atoi(value); err == nil && seconds >= 0 {
                if wait := time.Duration(seconds) * time.Second; wait > delay {
                    delay = wait
                }
            } else if date, err := http.ParseTime(value); err == nil {
                if wait := time.Until(date); wait > delay {
                    delay = wait
                }
            }
            time.Sleep(delay)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return fmt.Errorf("discovery status %d: %s", resp.StatusCode, body)
        }
        var manifest any
        if err := json.Unmarshal(body, &manifest); err != nil {
            return err
        }
        encoder := json.NewEncoder(os.Stdout)
        encoder.SetIndent("", "  ")
        return encoder.Encode(manifest)
    }
    return fmt.Errorf("discovery retry budget exhausted")
}

func main() {
    if err := inspect(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

Use the manifest's path field when selecting the publishing capability, then inspect that capability's request and response schemas before writing its adapter. Don't derive payload fields from a description or copy an application event into a provider request unchanged. Discovery describes the API; contractual review still establishes the data-processing boundary.

For the application check, authenticate the principal, resolve tenant and document membership from trusted state, and authorize the operation before deriving the channel destination. A browser cursor event and a caption worker event must pass different publisher rules. Repeat that check when membership changes; don't assume a connection's initial admission establishes perpetual permission.

At the publishing boundary, give each logical segment a stable identity, make retries idempotent, honor rate-limit backoff, and check actual response status before advancing delivery state. Confirm the selected operation's idempotency contract instead of assuming every platform operation shares one. For freshness accounting, preserve the segment's original timing across retries; a freshly retried request is not freshly spoken audio.

## Where the recommendation stops

This segmented approach fits meeting captions that tolerate seconds of delay. It doesn't meet a requirement for millisecond speech feedback, and captions don't solve cursor synchronization: the editor still needs update ordering, membership policy, and reconnect behavior. Where a specialist's verified region or deletion commitments are mandatory, those commitments should decide the provider boundary before integration breadth does.

Use the delivery SLO to select the transport and the data-handling requirements to select the processors. Neither decision should be delegated to a browser-supplied room name.

## Sources

References for the delivery, authorization, and media contracts to review:

- [W3C WebRTC 1.0](https://www.w3.org/TR/webrtc/)
- [Ably token authentication](https://ably.com/docs/auth/token)
- [Pusher Channels authorization](https://pusher.com/docs/channels/server_api/authorizing-users/)
- [Liveblocks authentication](https://liveblocks.io/docs/authentication)
- [LiveKit access tokens](https://docs.livekit.io/home/get-started/authentication/)

If this server-side publishing boundary fits your editor, start with the schemas and examples in the [Infrai documentation](https://docs.infrai.cc).
