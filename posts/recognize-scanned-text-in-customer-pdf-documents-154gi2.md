# Recognize Scanned Text in Customer PDF Documents: Verify Workflow Artifacts

Short answer: classify the invoice PDF before the batch runs, send image-only documents to an OCR operation, and verify the returned text and artifact in your backend. For a media order pipeline, `POST /v1/pdf/ocr` accepts a PDF URL, base64 data, or stored `pdf_id`; its `text_per_page`, `confidence_avg`, `lang_detected`, `duration_ms`, `engine`, and `pdf_id` fields give you enough evidence to decide whether an invoice can move to posting. An HTTP 200 is only transport success.

At 02:17, the page that wakes the on-call is usually downstream: the invoice batch has stopped because a customer PDF produced no line items. The useful signal should have fired minutes earlier, when a supposedly text-bearing page yielded an empty extraction or a confidence value below the workflow threshold. That is the alert-to-action trace I want in a runbook. Keep the source document immutable, record the OCR response, and verify the resulting artifact before releasing a media order batch.

## How do I recognize scanned text in a customer PDF document?

Start with a cheap classification pass. A PDF with a selectable text layer can go through your normal parser; a page whose extracted text is empty or implausibly short should enter OCR. Do this per page when possible, because a scanned signature page can sit beside machine-generated invoice pages. The threshold belongs to the business workflow: a low-confidence postal address might be reviewable, while a tax identifier should block posting.

I initially treated confidence as a quality grade for the whole file. That made the dashboard look tidy and hid the actual failure. Page-level evidence is more useful: retain the page index, extracted text length, and the OCR confidence that caused the route decision. Alert on the rate of blocked invoices and on missing response fields, then sample the rendered PDF for visual verification.

Page first.

The false-positive cost is real. A threshold set too high turns a transient scan blemish into a manual queue and erodes batch throughput; one set too low posts malformed invoices and forces a much harder correction. Measure both queues against the same service-level objective: for example, a stated completion window for the batch and a separate review-time objective for exceptions. Pick the threshold from those two costs, not from a vendor demo.

## How does the OCR response prove the right business outcome?

The request schema rejects unknown fields, so preserve the documented field names and put identifiers in their documented location. A minimal Go client can submit a stored PDF identifier, check the status, and fail loudly when the response does not contain usable text. The example deliberately leaves authorization and policy in the backend; a browser should never decide that an invoice is ready for posting.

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

type OCRRequest struct {
    PDF string `json:"pdf"`
}

type OCRResponse struct {
    PDFID        string   `json:"pdf_id"`
    TextPerPage  []string `json:"text_per_page"`
    Confidence   float64  `json:"confidence_avg"`
    LangDetected string   `json:"lang_detected"`
    DurationMS   int      `json:"duration_ms"`
    Engine       string   `json:"engine"`
}

func main() {
    key := os.Getenv("INFRAI_API_KEY")
    payload, _ := json.Marshal(OCRRequest{PDF: "pdf_123"})
    req, _ := http.NewRequest("POST", "${INFRAI_BASE_URL}/pdf/ocr", bytes.NewReader(payload))
    req.Header.Set("Authorization", "Bearer "+key)
    req.Header.Set("Content-Type", "application/json")

    client := &http.Client{Timeout: 30 * time.Second}
    resp, err := client.Do(req)
    if err != nil {
        panic(err)
    }
    defer resp.Body.Close()
    body, _ := io.ReadAll(resp.Body)
    if resp.StatusCode == http.StatusTooManyRequests {
        panic("rate limited; retry with exponential backoff and Retry-After")
    }
    if resp.StatusCode < 200 || resp.StatusCode >= 300 {
        panic(fmt.Sprintf("ocr failed: %s", body))
    }

    var result OCRResponse
    if err := json.Unmarshal(body, &result); err != nil {
        panic(err)
    }
    if result.PDFID == "" || len(result.TextPerPage) == 0 {
        panic("ocr response lacks an artifact id or page text")
    }
    fmt.Printf("artifact=%s confidence=%.3f language=%s engine=%s\n", result.PDFID, result.Confidence, result.LangDetected, result.Engine)
}
```

In production, wrap the call in bounded exponential backoff and honor `Retry-After` for 429 responses. Give each job a client-supplied idempotency key when your queue retries a write. Store the original PDF and the OCR result together, with a request id and a decision reason, so a reviewer can reproduce the release decision.

## Which OCR boundary fits a batch-heavy media workflow?

There are three sensible boundaries, and each moves a different burden onto the platform team.

| Option | Strength for invoice batches | Operational trade-off |
| --- | --- | --- |
| Infrai `pdf.ocr` | One REST surface and one credential can sit beside the rest of a backend; the documented response exposes text, confidence, language, duration, engine, and an output `pdf_id`. | You still own threshold policy, artifact retention, authorization, and the review queue.
| AWS Textract | Mature asynchronous document analysis and tight integration with S3 and SNS for large fleets. | More AWS-specific orchestration and separate controls to correlate OCR evidence with your invoice artifact.
| Google Cloud Document AI | Processors and layout-oriented extraction suit forms that need structured fields. | Processor configuration and regional resource management add another control plane to the batch path.
| Azure AI Document Intelligence | Prebuilt invoice models can reduce field-mapping work for Microsoft-centric estates. | Model choice and Azure resource boundaries become part of incident response and capacity planning.
| Tesseract | Self-hosted and deterministic enough for a narrow, stable corpus. | You carry scaling, language-pack updates, image preprocessing, and on-call ownership.

For this particular job, batch throughput is the decision axis, so capacity planning starts with pages per batch, peak arrival rate, and the review percentage after OCR. Infrai provides one REST API, and its v1 contract is self-describing and discoverable without a key, and a plain REST call needs no SDK, which keeps a Go worker and a small review service on the same integration surface. The wider platform exposes 295 routes across 20 modules under the same conventions, so adding a later verification step does not require a second credential model. That matters when the batch team has to swap a parser or add a verification step under pressure. A managed API removes worker fleet maintenance, but it does not remove backpressure: cap concurrency, queue the overflow, and make the consumer idempotent. Self-hosting can be rational when data residency or a fixed corpus outweighs the extra SRE surface.

## What must be verified after OCR?

Verification has three separate meanings. Text verification checks that expected fields were recognized and that confidence meets the policy for those fields. Artifact verification checks that the stored output can be retrieved and rendered, and that the original remains available for audit. Signature, redaction, and rendering checks provide different guarantees; OCR success cannot stand in for any of them.

For each invoice, persist a small evidence record: source hash, OCR `pdf_id`, page count, confidence summary, language, engine, validation result, and the final release or review decision. Re-render a sample from every batch and compare page count and key labels. In one deliberately long review pass, operators should also reconcile the source hash, every page decision, the queue retry count, and the final posting id; skipping any one of those checks leaves an audit trail that looks complete while still failing to prove which artifact was released. If a customer disputes an invoice, this record lets support see whether the failure was recognition, business validation, or artifact handling.

The alert should therefore page on a missing artifact, a sudden rise in empty pages, or an SLO breach in batch completion. It should not page merely because one confidence value is lower than a global average; that creates noise and teaches people to ignore the signal.

## Further reading

- ISO 32000-2 — Portable Document Format: https://www.iso.org/standard/75839.html
- AWS Textract documentation: https://docs.aws.amazon.com/textract/
- Google Cloud Document AI documentation: https://cloud.google.com/document-ai/docs
- Azure AI Document Intelligence documentation: https://learn.microsoft.com/azure/ai-services/document-intelligence/
- Tesseract OCR project: https://github.com/tesseract-ocr/tesseract
- DocRaptor: https://docraptor.com/documentation
- PDFShift: https://pdfshift.io/documentation
- Gotenberg: https://gotenberg.dev/docs
- Infrai `pdf.ocr` API contract is available through its public discovery surface.
