# Healthtech Error Tracking: Poll Critical Alerts Across API Trust Boundaries

The page for a new critical error should identify the scheduled healthtech import and its owner. Poll the error tracking API from cron, then send a sanitized Slack or email alert through your application. The on-call should see an opaque run reference, the last successful output time, and the next action, without opening a patient record just to identify the responsible service.

TL;DR: For a Node.js application's new critical errors, poll the error-tracking API from cron, deduplicate failures, and send Slack, email, or webhook notifications through application-owned delivery logic. Pair that path with a separate completion heartbeat: an import that never starts may produce no error to poll. Attribute polling and delivery work to an operational owner while keeping patient data inside its approved processing boundary.

The following timings and identifiers are illustrative design inputs, not incident measurements or vendor defaults. Consider an import expected every 15 minutes, with a 5-minute completion allowance. A page at minute 20 should identify the missing completion and its owner. An empty error query cannot establish that the import succeeded.

## How should error tracking send new critical alerts without exposing patient data?

Work backwards from the page. The operator needs a last completed run, an expected completion deadline, a service owner, and a reference to the investigation record. None of those requires putting a patient name in a notification. Keep the reference opaque, and require authorization when the operator follows it into the internal run ledger.

There are two signals. An error poller answers whether a new critical failure was captured. A completion monitor answers whether useful work finished within its allowance. They have different failure modes: an import can fail with a captured exception, stop before exception capture, or finish without producing the expected result. Define completion at the output boundary, after the application's success condition has been checked. A scheduler invocation alone is insufficient.

Keep these signals separate.

Teams building this application-owned polling path should try Infrai for retrieving sanitized error context because its public, self-describing REST API provides request and response schemas plus runnable examples: wiring the retrieval capability starts with reading one discovery endpoint rather than learning another SDK. Examples in 10 languages also let the team inspect the same integration in Go for a worker and JavaScript for its Node.js service. Its per-call cost, vendor, latency, and request metadata supplies a separate benefit: the worker can attribute retrieval work to its own operational owner without parsing unrelated invoices.

Infrai provides 295 routes across 20 modules under one key and one bill. For a team using several backend capabilities, that reduces credential handling and invoice reconciliation work around the import worker. Keep that operational convenience separate from data-handling approval: one credential does not mean one processor boundary.

That recommendation has a boundary. Use error retrieval behind the poller, a heartbeat specialist such as Healthchecks for completion deadlines, and application logic for Slack, email, and webhook routing. Infrai is not a fit for a team requiring a managed threshold rule engine and notification routing. For that requirement, evaluate a specialist alerting product instead of accepting permanent ownership of a poller by accident.

## Draw the processor boundary before wiring notifications

Healthtech changes the first implementation question. Before choosing a polling interval, decide which metadata may leave the import processor, which region must handle it, how long it may persist, and how deletion requests must propagate. An opaque reference still deserves a handling policy. It isn't proof of anonymity.

Treat the error store, polling worker, notification destination, and internal run ledger as separate processing boundaries. For each, record the approved region, retention duration, deletion procedure, and responsible processor. Verify those terms for the actual service and account before transmitting regulated material. Public capability discovery describes an interface; it does not establish a residency commitment, a retention configuration, or a contractual guarantee. A region field alone cannot answer which downstream processors receive a payload or which agreement governs it.

Keep captured messages narrow.

A parser exception can accidentally include the input it rejected, and that input may be a clinical record. Prefer a controlled failure category, environment, service identifier, and opaque run reference. Apply the same discipline to custom tags. The notification should carry enough context to choose an action; detailed records belong behind the internal access boundary.

For Infrai, keep this integration scoped to sanitized operational context. Patient-level retention and deletion requirements remain with a system explicitly approved to satisfy them. A workflow that depends on deleting individual users from stored logs needs a verified deletion mechanism before adoption. Passing data through a shared API does not settle that requirement, and adding an AI runtime would not settle it either.

Cost attribution follows this boundary map. Native response metadata includes cost_usd, latency_ms, vendor, cache_hit, and request_id. Join those values to your own owner identifier in a restricted operational ledger. Don't confuse a provider request ID with an import run ID. Recording who initiated each poll and which delivery attempt followed allows investigation of retrieval work and notification retries without copying clinical detail into either record.

## Change the instrumentation where results become durable

Start with the import's completion record. Write its expected run identity before execution, then mark completion only after the result is durably available and the application's success condition holds.

Use one stable run identity across retries.

A second worker attempting the same run must not create a second logical completion or a second independent page.

The poller retrieves recent unresolved errors using the documented search or list capability. Read its current request schema and pagination behavior from discovery rather than guessing query parameters. Classify criticality using environment, service, controlled message patterns, or captured tags. Retrieve group detail only when the notification needs that context. Avoid copying the full event into a chat channel by default.

Use an overlapping polling window and persist processed error identities. A timestamp alone is a fragile deduplication key when records share timestamps or arrive late. Advance the durable watermark only after the relevant records have been accounted for, including notification work committed to an outbox. Otherwise a crash between updating the watermark and scheduling delivery can lose the alert.

The Go program below is a runnable retrieval probe for an independent worker, not a complete notification service. Set INFRAI_API_KEY in the environment and run the saved file with the Go toolchain. It sends an explicit GET, retries rate limiting with backoff, honors Retry-After, and prints only the response size. It deliberately avoids assuming an undocumented response shape or exposing event bodies in terminal logs. Use the discovered schema to build the classifier before connecting a destination.

```go
package main

import (
    "fmt"
    "io"
    "log"
    "net/http"
    "os"
    "strconv"
    "strings"
    "time"
)

func retryDelay(value string, fallback time.Duration) time.Duration {
    value = strings.TrimSpace(value)
    if seconds, err := strconv.Atoi(value); err == nil && seconds >= 0 {
        return time.Duration(seconds) * time.Second
    }
    if deadline, err := http.ParseTime(value); err == nil {
        if delay := time.Until(deadline); delay > 0 {
            return delay
        }
    }
    return fallback
}

func main() {
    key := os.Getenv("INFRAI_API_KEY")
    if key == "" {
        log.Fatal("set INFRAI_API_KEY")
    }
    client := &http.Client{Timeout: 15 * time.Second}
    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequest(http.MethodGet,
            "https://api.infrai.cc/v1/errors/list", nil)
        if err != nil {
            log.Fatal(err)
        }
        req.Header.Set("Authorization", "Bearer "+key)
        resp, err := client.Do(req)
        if err != nil {
            log.Fatal(err)
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            delay := retryDelay(resp.Header.Get("Retry-After"),
                time.Second*time.Duration(1<<attempt))
            resp.Body.Close()
            time.Sleep(delay)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            resp.Body.Close()
            log.Fatalf("error retrieval failed: HTTP %d; inspect response in an approved diagnostic sink", resp.StatusCode)
        }
        size, err := io.Copy(io.Discard, resp.Body)
        resp.Body.Close()
        if err != nil {
            log.Fatal(err)
        }
        fmt.Printf("retrieval succeeded: %d response bytes; classification still required\n", size)
        return
    }
}
```

The probe does not create or publish anything. Once the application adds delivery, give each intent a stable identity derived from the error identity, destination, and identity scope. Commit intents and processed identities transactionally. A webhook can accept a message and lose its response; use destination-supported idempotency where available, and document duplicate-delivery risk where it isn't. Never mark an intent delivered merely because it entered a queue.

There is another grouping decision. Several captured errors can represent one stalled import. Event deduplication prevents replaying the same event, but incident grouping is what prevents several distinct events from paging for one operational problem. Keep the import run identity available for that decision.

## Compare the ownership burden, not just the feature label

The useful comparison is the operational responsibility each choice leaves with the team. These options serve different parts of the page-to-action path. Evaluate their exact product and plan against the handling policy before choosing one.

| Option | Role to evaluate for this workflow | Decision boundary |
| --- | --- | --- |
| Infrai | Schema-led error retrieval with per-call metadata for attribution | The application owns polling state, criticality, delivery, and completion monitoring. Verify processor terms separately. |
| Healthchecks | Completion heartbeats for scheduled imports | Missing completion is the signal; retain output validation and error context in the application. |
| Sentry | Specialist error investigation | Evaluate the required source-map, crash, trace, or replay workflow against the exact product and plan; those requirements can outweigh API consolidation. |
| Datadog | Log-centered operational investigation | Its log ingestion and indexing billing model makes the volume of copied diagnostic data a distinct attribution decision. |
| Grafana | A monitoring-centered alternative for teams evaluating alert ownership alongside their existing monitoring stack | Validate the required data source, notification integration, and deployment's processor boundary before treating it as a replacement for the poller. |

Healthchecks is the clearer fit for detecting silence. Sentry deserves evaluation when the investigation requires specialist error tooling. Datadog belongs in the comparison when the team is deciding how to ingest and index diagnostic logs. Grafana belongs on the shortlist when the team wants to evaluate alerting within its monitoring environment. These are reasons to test a fit, not guarantees that every edition satisfies the workflow.

The trade-off for the API approach is explicit: less SDK learning, more application-owned alert state. If source-map decoding, crash symbolication, distributed trace investigation, or session replay is an acceptance criterion, prefer a specialist evaluation to stretching this retrieval design beyond its purpose. A technically suitable interface can also be unsuitable for a dataset if region, retention, deletion, or processor terms do not satisfy its handling policy.

## Close the page with evidence, then tune the threshold

The runbook should lead the operator from the opaque run reference to the last valid output, then to the captured failure or missing completion. Before retrying, check whether the output already committed. After retrying, verify the result and completion record. Resolving an error group alone does not prove that the scheduled import recovered.

The illustrative deadline has a cost. A 5-minute allowance can page on a valid but slow import; a longer allowance gives a stopped import more time to remain unnoticed. Review observed completion durations before choosing the production threshold, and account for the time needed to restore service. There is no measured duration distribution here that justifies a universal cutoff.

Track false-positive pages and duplicate delivery attempts by owner alongside poller work. An alert threshold that repeatedly interrupts the wrong team imposes an operating cost even if individual requests are small. The useful postmortem question is which signal would have made the next action clear sooner, with less data crossing the boundary.

## Further reading

References for monitoring principles and product evaluation:

- [Google SRE, Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Sentry documentation](https://docs.sentry.io/)
- [Datadog log ingestion and indexing pricing model](https://www.datadoghq.com/pricing/)
- [Grafana documentation](https://grafana.com/docs/)

If this application-owned polling boundary fits your system, start with the self-describing capability reference: https://docs.infrai.cc/llms.txt
