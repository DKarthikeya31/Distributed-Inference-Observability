# Inference Service Monitoring

A production-oriented observability setup for an ML inference API. It
brings metrics, dashboards, distributed traces, request-level latency
analysis, and overload detection into one place.

The goal is simple: when an inference request becomes slow or fails, an
engineer should be able to identify **what happened, when it started,
which endpoint was affected, and where time was spent**.

> **Implementation note:** This README describes a reference
> implementation using a Python/FastAPI inference service, Prometheus,
> Grafana, OpenTelemetry, and Tempo. Replace the example service names,
> ports, and commands with the values used in your repository.

## 1. What this project provides

-   **Metrics:** Request volume, error rate, latency, in-flight
    requests, and inference-specific measurements.
-   **Dashboards:** A Grafana overview for service health, traffic,
    latency, and resource usage.
-   **Distributed tracing:** End-to-end traces for following a request
    across API, preprocessing, model execution, and downstream
    dependencies.
-   **Request-level latency analysis:** Per-trace breakdowns to identify
    whether time is spent in queueing, preprocessing, model execution,
    or post-processing.
-   **Failure and overload detection:** Signals and alert rules for
    elevated errors, high latency, saturation, and unhealthy service
    instances.

## 2. Architecture

``` text
                 ┌─────────────────────────┐
Client ─────────▶│ Inference API (FastAPI) │
                 │                         │
                 │ /predict                │
                 │ /metrics                │
                 │ OpenTelemetry SDK       │
                 └───────────┬─────────────┘
                             │
               ┌─────────────┴─────────────┐
               │                           │
        Metrics scrape                 Trace export
               │                           │
       ┌───────▼────────┐          ┌────────▼────────┐
       │  Prometheus    │          │ OpenTelemetry   │
       │                │          │ Collector       │
       └───────┬────────┘          └────────┬────────┘
               │                           │
               │                           ▼
               │                    ┌───────────────┐
               │                    │ Tempo         │
               │                    │ Trace storage │
               │                    └───────┬───────┘
               │                            │
               └─────────────┬──────────────┘
                             ▼
                     ┌───────────────┐
                     │    Grafana    │
                     │ Dashboards,   │
                     │ traces, alerts│
                     └───────────────┘
```

### Request flow

1.  A client sends a prediction request to the inference API.
2.  The API records request metrics and creates a trace.
3.  The request is broken into useful spans, such as preprocessing,
    model execution, and post-processing.
4.  Prometheus scrapes the service's `/metrics` endpoint.
5.  The OpenTelemetry Collector receives and forwards trace data to
    Tempo.
6.  Grafana displays metrics and traces so an engineer can investigate
    abnormal behaviour.

## 3. Technology choices

  Component                 Responsibility
  ------------------------- -----------------------------------------------
  FastAPI                   Inference HTTP API
  Prometheus                Metrics collection and time-series queries
  Grafana                   Dashboards and alert visualisation
  OpenTelemetry             Trace instrumentation and context propagation
  OpenTelemetry Collector   Receives, processes, and exports telemetry
  Tempo                     Distributed trace storage and retrieval
  Docker Compose            Local development environment

Prometheus and tracing solve different problems. Metrics show **that** a
service is unhealthy and how widely the issue is affecting users. Traces
help explain **why** an individual request was slow or failed.

## 4. Metrics to collect

Metric names below are examples. Keep names and labels consistent with
the actual instrumentation.

  ---------------------------------------------------------------------------------
  Metric                            Type                    What it tells us
  --------------------------------- ----------------------- -----------------------
  `http_requests_total`             Counter                 Total HTTP requests,
                                                            grouped by route,
                                                            method, and status

  `http_request_duration_seconds`   Histogram               Request latency
                                                            distribution

  `http_requests_in_flight`         Gauge                   Requests currently
                                                            being processed

  `inference_requests_total`        Counter                 Inference requests by
                                                            outcome and model

  `inference_duration_seconds`      Histogram               Time spent running
                                                            model inference

  `inference_queue_wait_seconds`    Histogram               Time a request waits
                                                            before execution

  `inference_batch_size`            Histogram               Number of inputs
                                                            processed per batch

  `process_cpu_seconds_total`       Counter                 CPU time consumed by
                                                            the process

  `process_resident_memory_bytes`   Gauge                   Resident memory usage
  ---------------------------------------------------------------------------------

### Label design

Use labels that have a small, bounded set of values, for example:

-   `method`: `GET`, `POST`
-   `route`: `/predict`, `/health`
-   `status_code`: `200`, `400`, `500`
-   `model`: a controlled model identifier such as `classifier-v1`
-   `outcome`: `success`, `error`, `timeout`

**Do not use** request IDs, user IDs, raw URLs, prompt text, input data,
or exception messages as Prometheus labels. These create high
cardinality, increase storage costs, and may expose sensitive
information. Put request-specific details in traces or structured logs
instead.

## 5. Grafana dashboards

The dashboard should answer operational questions quickly, rather than
simply display every available metric.

### Service overview

-   Request rate (requests per second)
-   Success and error rate
-   p50, p95, and p99 request latency
-   Number of in-flight requests
-   CPU and memory usage
-   Healthy and unavailable instances

### Inference performance

-   Inference duration: p50, p95, and p99
-   Queue wait time
-   Preprocessing and post-processing duration
-   Batch size distribution
-   Latency by model version
-   Timeout and model execution failure counts

### Suggested investigation sequence

1.  Check whether request volume changed.
2.  Compare p95/p99 latency with the normal baseline.
3.  Check error rate and status-code distribution.
4.  Inspect in-flight requests, CPU, and memory.
5.  Open a slow or failed trace and inspect its span timeline.
6.  Compare the affected model version or deployment with a healthy one.

## 6. Distributed tracing

A trace represents one request as it moves through the service. Each
operation is represented by a span.

Recommended spans:

``` text
POST /predict
├── validate_request
├── preprocess
├── queue_wait
├── model_inference
└── postprocess
```

Each span should record:

-   Operation name and duration
-   Trace and span identifiers
-   Outcome or error status
-   Relevant, non-sensitive attributes (for example, model version and
    batch size)

Propagate trace context across service boundaries using W3C Trace
Context where supported. Record exceptions on the relevant span, but do
not attach secrets, raw prompts, personal data, or full request
payloads.

## 7. Request-level latency analysis

Aggregate metrics identify a latency problem; a trace helps locate the
expensive operation.

For each sampled request, inspect:

  Stage             Measurement
  ----------------- ----------------------------------------------------
  API handling      Total server-side request duration
  Preprocessing     Input validation and transformation time
  Queue wait        Time waiting for an available worker or model slot
  Model execution   Time spent in the inference runtime
  Post-processing   Output conversion and response preparation

For example, if p95 latency rises while model execution duration remains
stable, inspect queue wait, worker saturation, and preprocessing before
changing the model.

Keep the distinction between **end-to-end latency** and **model
execution time** explicit. They are not interchangeable.

## 8. Failure and overload detection

Use a combination of symptoms. A single metric rarely explains an
incident.

  -----------------------------------------------------------------------
  Condition               Signals to watch        First checks
  ----------------------- ----------------------- -----------------------
  Increased failures      5xx rate, inference     Recent deploy, model
                          error count             exceptions, dependency
                                                  health

  Slow requests           p95/p99 latency         Trace spans, queue
                                                  wait, downstream calls

  Overload                In-flight requests,     Worker capacity,
                          queue wait, CPU/GPU     concurrency, traffic
                          utilisation             spike

  Resource exhaustion     Memory growth,          Memory leaks, batch
                          restarts, OOM events    size, model loading

  Model timeout           Timeout count and       Runtime health, input
                          inference duration      size, model
                                                  availability
  -----------------------------------------------------------------------

### Example Prometheus alert rules

These are starting points, not universal production thresholds. Tune
them using the service's SLO, traffic profile, and normal operating
baseline.

``` yaml
groups:
  - name: inference-service
    rules:
      - alert: HighServerErrorRate
        expr: |
          sum(rate(http_requests_total{status_code=~"5.."}[5m]))
          /
          clamp_min(sum(rate(http_requests_total[5m])), 0.001)
          > 0.05
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Inference API server error rate is above 5%"

      - alert: HighRequestLatency
        expr: |
          histogram_quantile(
            0.95,
            sum by (le) (rate(http_request_duration_seconds_bucket[5m]))
          ) > 1
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Inference API p95 latency is above 1 second"

      - alert: HighInferenceQueueWait
        expr: |
          histogram_quantile(
            0.95,
            sum by (le) (rate(inference_queue_wait_seconds_bucket[5m]))
          ) > 0.5
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Inference queue wait p95 is above 500 ms"
```

The alert expressions assume the example metric names and labels are
exported by the service. Validate each expression in Prometheus before
enabling alert notifications. Add a `job` or service label to the
selectors if Prometheus scrapes multiple services.

## 9. Run locally

The following is the expected local workflow. It assumes the repository
contains a Docker Compose file and the service exposes `/metrics`.

``` bash
# Clone the repository
git clone <repository-url>
cd <repository-directory>

# Start the monitoring stack
docker compose up -d

# Check running containers
docker compose ps

# Follow service logs
docker compose logs -f inference-api
```

Open these endpoints:

  Service             Local URL
  ------------------- ----------------------------
  Inference API       http://localhost:8000
  API documentation   http://localhost:8000/docs
  Prometheus          http://localhost:9090
  Grafana             http://localhost:3000
  Tempo               http://localhost:3200

The URLs and service names are defaults for this reference setup;
confirm them against your Compose configuration. Configure Grafana data
sources for Prometheus and Tempo. Do not expose monitoring endpoints or
default credentials publicly.

## 10. Validate the setup

Use this checklist after starting the stack:

-   [ ] The inference API health endpoint responds successfully.
-   [ ] The `/metrics` endpoint returns Prometheus metrics.
-   [ ] Prometheus reports the inference service target as `UP`.
-   [ ] A test prediction increments the request and inference counters.
-   [ ] Request latency appears in the histogram.
-   [ ] A trace is visible in Tempo and can be opened from Grafana.
-   [ ] The trace contains the expected request and inference spans.
-   [ ] A controlled test error is visible in metrics and traces.
-   [ ] Alert expressions return the expected result for test data.

Do not test overload against a shared or public deployment. Use a
controlled environment and a defined traffic limit.

## 11. Production considerations

Before deploying beyond local development:

-   **Security:** Restrict Prometheus, Grafana, Tempo, and `/metrics` to
    trusted networks. Use authentication, TLS, and managed secrets.
-   **Sampling:** Use head or tail sampling appropriate to traffic
    volume. Consider retaining errors and slow traces at a higher rate.
-   **Retention:** Set explicit metric and trace retention policies
    based on operational and compliance needs.
-   **Cardinality:** Avoid unbounded metric labels. Review cardinality
    before adding new dimensions.
-   **SLOs:** Define availability and latency objectives from actual
    product requirements; align alert thresholds with error budgets.
-   **Capacity:** Monitor collector queues, dropped telemetry, storage
    growth, and scrape failures.
-   **Resilience:** Ensure telemetry export failures do not block or
    materially slow inference requests.
-   **Privacy:** Never export credentials, personal data, raw prompts,
    or sensitive model inputs unless there is an approved and protected
    use case.

## 12. Repository structure

A clean layout could look like this:

``` text
.
├── app/
│   ├── main.py
│   ├── inference.py
│   └── observability.py
├── monitoring/
│   ├── prometheus.yml
│   ├── alerts.yml
│   ├── otel-collector.yml
│   └── grafana/
│       ├── dashboards/
│       └── provisioning/
├── tests/
│   ├── test_health.py
│   └── test_metrics.py
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── README.md
```

Adapt this structure to the actual files in the repository. Do not
include configuration files or features that have not been implemented.

## 13. Next improvements

-   Add GPU utilisation and GPU memory metrics if inference runs on
    accelerators.
-   Track model version and deployment revision in dashboards and
    traces.
-   Add load tests to establish a baseline for throughput and p95/p99
    latency.
-   Add SLO-based alerts and an incident runbook.
-   Add trace-to-log correlation using trace IDs in structured logs.

## 14. Project outcome

The monitoring stack gives engineers three complementary views of an
inference service:

1.  **Metrics** show service health and trends over time.
2.  **Dashboards** make operational signals easy to inspect.
3.  **Traces** explain the work performed by an individual request.

Together, these signals help detect failures and overload early, isolate
latency bottlenecks, and make inference-service behaviour easier to
operate in production.
