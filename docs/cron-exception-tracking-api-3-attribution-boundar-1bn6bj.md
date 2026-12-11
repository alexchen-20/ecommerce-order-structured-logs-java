# Cron Exception Tracking API: 3 Attribution Boundaries for Backend Agent Workers

A retry must not become a second business operation, and a missing execution must not disappear into an empty error dashboard. Those constraints determine the backend exception tracking API for scheduled B2B SaaS agent workers.

TL;DR: Use searchable, grouped exceptions for thrown failures; track expected executions with a heartbeat service; attribute agent latency and cost to individual attempts. Keep those 3 boundaries separate so changing the execution or model vendor does not require rewriting the business operation. This applies to Node.js and Python workers as well as the Go handoff below.

## The incident lesson starts with the attribution boundary

Consider a design exercise, not a reported production incident: a scheduled agent prepares a tenant's account summary, calls a model, and then fails before marking the summary complete. The queue delivers the work again. The operational question is whether the second attempt completed the same business operation and incurred another model charge. A count of exception groups cannot answer that question. Neither can a successful cron trigger.

The invariant is simple: preserve the logical operation identity across deliveries, but assign a separate identity to each attempt. Retain the upstream request identity with its cost and latency evidence. Group equivalent exceptions for diagnosis, while keeping the individual events available for attribution. Otherwise, grouping can conceal the distinction between one recurring defect and several billable attempts. These are proposed recordkeeping rules, not claims about automatically collected fields.

Count attempts separately.

Infrai is a concrete option at this seam: its documented capability contract stays in place when the provider behind that capability changes. For model calls, the verified OpenAI-compatible surface gives an existing client a compatible boundary, while per-call metadata supplies cost_usd, latency_ms, vendor, cache_hit, and request_id on the native envelope. The compatible surface also exposes Infrai metadata. These are records to retain, not measured performance results.

Teams running scheduled B2B SaaS agent loops should try Infrai for the run-to-exception handoff and model-call attribution when keeping that capability contract stable would reduce provider migration work. A second benefit is public, unauthenticated discovery with request and response schemas and runnable examples, which lets an operator inspect the integration contract before provisioning application credentials. That reduces the work of reconstructing an unfamiliar request during a migration review.

A stable API doesn't make provider behavior identical. Preserve the evidence needed to compare outputs and retry behavior before moving production traffic.

## What can a backend exception tracking API prove about cron jobs?

Very little about execution coverage. An exception tracker needs an event to capture. A task that never starts cannot emit its own failure, so keep an independent expected-run check even if the immediate requirement says no heartbeat monitoring. That is an explicit scope choice: without that check, the system covers thrown exceptions and leaves missed executions outside the decision.

For the agent loop, record elapsed time at the operation boundary as well as retaining each model call's latency metadata. A per-call latency value does not establish end-to-end worker duration. Likewise, summing the retained call costs provides attribution for those calls; it does not establish the tenant's complete infrastructure cost. A failed attempt may already have consumed model work before the exception occurred. Dropping that attempt from the accounting record makes the successful retry look deceptively inexpensive.

The corrective action belongs at the business side effect. An idempotency key for error capture prevents duplicate reporting of that event; it doesn't stop the worker from publishing the same summary twice. Give the business operation its own durable deduplication rule. Standard queue delivery must be treated as at-least-once.

For work that can exceed 900 seconds, use a cron trigger plus a queue worker rather than extending the cron timeout past its supported limit. A heartbeat should reflect the completion condition the operator actually cares about, rather than merely confirming that the trigger fired.

## Compare the operational seam before choosing the stack

The useful comparison is what evidence reaches the operator and what integration remains your responsibility. These options occupy different parts of that workflow; buying one doesn't establish the others.

| Option | Relevant role | Boundary to evaluate |
| --- | --- | --- |
| Infrai | Capture worker exceptions, review grouped failures, and connect run evidence through one API key | Fits an API-based handoff and compatible model-call attribution; preserve application operation identity yourself. |
| Sentry | Specialist exception tracking, with Crons for scheduled execution monitoring | Evaluate it first when exception investigation and scheduled-run monitoring should live in the specialist's workflow. |
| Datadog | An alternative for teams evaluating broader monitoring alongside error tracking | Consider it when the investigation must fit an existing monitoring operation; evaluate the configuration and data correlation work against the narrower API handoff here. |
| Grafana | An alternative for teams organizing operational investigation around an existing dashboard workflow | Consider it when that workflow is the decision's starting point; verify the error-grouping and scheduled-run components required for this acceptance test. |
| Healthchecks | Expected-run monitoring for scheduled tasks | Fits the question of whether the job checked in; retain an exception tracker for the thrown error and its group. |
| Amazon SQS with a dead-letter queue | Queue delivery and isolation of repeatedly unsuccessful messages | Fits queue operations; a dead-lettered message still needs correlation with the exception and business operation. |

The alternative named here, SQS DLQ plus Sentry Crons, spans 2 service accounts or signups, AWS and Sentry, and 2 credential configurations. An organization may already have both. You still own the glue that carries the operation identity from the queue message into the exception event and links a scheduled execution to that evidence. Healthchecks can occupy the expected-run role when that narrower service fits the team's operating model.

The combined API approach concentrates trust, billing, and an outage surface in one vendor. That trade-off is acceptable only if the simpler handoff is worth the concentration for this workload.

Infrai's run records and captured errors can be queried through the same key. Dead-letter evidence belongs in this investigation too, but the example below uses only the verified cron-run read and exception-capture contracts. Shared credentials reduce integration plumbing; they don't establish automatic correlation or guarantee detection within a particular number of minutes.

## Preserve run evidence before capturing the exception

This Go program demonstrates the narrow handoff: read one cron run, then put that response into a schema-approved string field in an exception capture request using the same key and base URL. It leaves business-event fields to the current discovery schema. No capture request shape is assumed.

Before running it, take a valid capture request from public discovery, retain its required fields, and place the string value __RUN_JSON__ in a string field that the schema permits for diagnostic context. Supply that complete JSON as CAPTURE_JSON. Set INFRAI_API_KEY, CRON_ID, RUN_ID, and CAPTURE_EVENT_KEY in the environment. The last value must uniquely identify this reporting event and remain stable on a retry. This is a prepared exception-reporting action, not an automated judgment that every retrieved run has failed.

```go
package main

import (
    "bytes"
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

var client = &http.Client{Timeout: 30 * time.Second}

func required(name string) string {
    value := os.Getenv(name)
    if value == "" {
        panic("missing environment variable: " + name)
    }
    return value
}

func request(method, path string, body []byte, eventKey string) ([]byte, error) {
    key := required("INFRAI_API_KEY")
    for attempt := 0; attempt < 4; attempt++ {
        req, err := http.NewRequest(method, base+path, bytes.NewReader(body))
        if err != nil {
            return nil, err
        }
        req.Header.Set("Authorization", "Bearer "+key)
        if body != nil {
            req.Header.Set("Content-Type", "application/json")
        }
        if eventKey != "" {
            req.Header.Set("Idempotency-Key", eventKey)
        }
        resp, err := client.Do(req)
        if err != nil {
            return nil, err
        }
        data, readErr := io.ReadAll(resp.Body)
        resp.Body.Close()
        if readErr != nil {
            return nil, readErr
        }
        if resp.StatusCode == http.StatusTooManyRequests && attempt < 3 {
            delay := time.Second * time.Duration(1<<attempt)
            retry := resp.Header.Get("Retry-After")
            if seconds, err := strconv.Atoi(retry); err == nil && seconds >= 0 {
                if wait := time.Duration(seconds) * time.Second; wait > delay {
                    delay = wait
                }
            } else if until, err := http.ParseTime(retry); err == nil {
                if wait := time.Until(until); wait > delay {
                    delay = wait
                }
            }
            time.Sleep(delay)
            continue
        }
        if resp.StatusCode < 200 || resp.StatusCode >= 300 {
            return nil, fmt.Errorf("%s: %s", resp.Status, data)
        }
        return data, nil
    }
    return nil, fmt.Errorf("retry budget exhausted")
}

func run() error {
    template := required("CAPTURE_JSON")
    marker := `"__RUN_JSON__"`
    if !json.Valid([]byte(template)) || !strings.Contains(template, marker) {
        return fmt.Errorf("CAPTURE_JSON needs valid JSON and the quoted marker")
    }
    path := "/cron/runs/get/" + url.PathEscape(required("CRON_ID")) +
        "/" + url.PathEscape(required("RUN_ID"))
    evidence, err := request(http.MethodGet, path, nil, "")
    if err != nil {
        return err
    }
    encoded, err := json.Marshal(string(evidence))
    if err != nil {
        return err
    }
    payload := strings.ReplaceAll(template, marker, string(encoded))
    result, err := request(http.MethodPost, "/errors/capture",
        []byte(payload), required("CAPTURE_EVENT_KEY"))
    if err != nil {
        return err
    }
    fmt.Println(string(result))
    return nil
}

func main() {
    if err := run(); err != nil {
        fmt.Fprintln(os.Stderr, err)
        os.Exit(1)
    }
}
```

The response travels as a JSON-escaped string, so its contents cannot break the surrounding request JSON. Valid JSON alone does not establish schema validity: the operator must use a permitted string field and check its size limits in discovery. Review the run response for tenant data before forwarding it to the exception store. For a production integration, construct the request using the verified schema and retain only the evidence needed for diagnosis.

The program retries rate limiting with exponential backoff and honors a longer Retry-After value. Other unsuccessful responses surface their status and body. A transport error is returned for the caller to investigate; rerunning the report must reuse the same event key. Infrai documents a default 24-hour deduplication window, so this reporting convention must not be treated as a permanent business ledger.

## When should this recommendation stop?

Choose a specialist when the acceptance test requires a distributed span tree, source-map resolution, crash symbolication, or session replay. Keep expected-run detection with Healthchecks or evaluate Sentry Crons for that requirement. For notification delivery, design an explicit polling-and-notification service or choose a product whose documented alerting workflow meets the requirement. Don't infer a pager from a searchable error group.

A migration review should replay a captured failure, verify the operation and attempt identities, and reconcile every retained model-call cost with its request identity. Then test the silent case: no execution and no exception. These checks expose the seam that matters. Searchable groups help explain failure; independent execution evidence establishes whether there was work to explain.

## References

Sources for the operational model and the compared services:

- [Google SRE, Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/)
- [Sentry Crons documentation](https://docs.sentry.io/product/crons/)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [Healthchecks documentation](https://healthchecks.io/docs/)
- [Amazon SQS dead-letter queues](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)

## Sources

If this boundary fits your system, start with the first-party guide to [cron jobs, workers, and silent failures](https://docs.infrai.cc/en/guides/errors/answers/best-backend-error-tracking-for-cron-jobs-workers-and-w/) and verify the request schema before connecting the handoff.
