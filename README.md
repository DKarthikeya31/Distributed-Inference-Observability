# Inference Service Observability

A monitoring and observability system for an ML inference API, built
with **FastAPI, Prometheus, Grafana, OpenTelemetry, and Tempo**.

The system collects service metrics, visualises performance, and traces
individual requests through the inference pipeline. It is designed to
help engineers answer three operational questions:

-   Is the service healthy?
-   Where is request latency coming from?
-   What changes when the service starts failing or becomes overloaded?

------------------------------------------------------------------------

## Architecture

``` text
                         ┌──────────────────────┐
Client ─────────────────▶│   FastAPI Inference  │
                         │        Service       │
                         │                      │
                         │  /predict  /metrics  │
                         │  OpenTelemetry SDK  │
                         └──────────┬───────────┘
                                    │
                     ┌──────────────┴──────────────┐
                     │                             │
                Metrics scrape                Trace export
                     │                             │
              ┌──────▼──────┐             ┌────────▼────────┐
              │ Prometheus  │             │ OTel Collector  │
              └──────┬──────┘             └────────┬────────┘
                     │                             │
                     │                      ┌──────▼──────┐
                     │                      │    Tempo    │
                     │                      └──────┬──────┘
                     │                             │
                     └──────────────┬──────────────┘
                                    ▼
                              ┌──────────┐
                              │ Grafana  │
                              │          │
                              │ Metrics  │
                              │ Traces   │
                              │ Alerts   │
                              └──────────┘
```

### Request lifecycle

1.  A client sends a prediction request to the FastAPI service.
2.  The service records request metrics and starts a distributed trace.
3.  The request is tracked through preprocessing, queue wait, model
    execution, and post-processing.
4.  Prometheus collects metrics from the service's `/metrics` endpoint.
5.  The OpenTelemetry Collector receives trace data and exports it to
    Tempo.
6.  Grafana brings metrics and traces together for investigation.

------------------------------------------------------------------------

## Technology Stack

  Technology                Purpose
  ------------------------- -----------------------------------------
  Python / FastAPI          Inference API
  Prometheus                Metrics collection and querying
  Grafana                   Dashboards and alert visualisation
  OpenTelemetry             Distributed tracing and instrumentation
  OpenTelemetry Collector   Telemetry collection and export
  Grafana Tempo             Trace storage
  Docker Compose            Local environment

------------------------------------------------------------------------

## 1. Metrics Collection

The service exposes a `/metrics` endpoint for Prometheus to scrape.

### Key metrics

  ---------------------------------------------------------------------------------
  Metric                            Type                    Description
  --------------------------------- ----------------------- -----------------------
  `http_requests_total`             Counter                 Total HTTP requests

  `http_request_duration_seconds`   Histogram               End-to-end request
                                                            latency

  `http_requests_in_flight`         Gauge                   Requests currently
                                                            being processed

  `inference_requests_total`        Counter                 Total inference
                                                            requests

  `inference_duration_seconds`      Histogram               Model execution time

  `inference_queue_wait_seconds`    Histogram               Time spent waiting for
                                                            inference capacity

  `inference_batch_size`            Histogram               Number of inputs
                                                            processed per batch
  ---------------------------------------------------------------------------------

These metrics help distinguish application-level latency from time spent
inside the model runtime.

### Metric labels

Use bounded labels such as:

-   `method`
-   `route`
-   `status_code`
-   `model`
-   `outcome`

Avoid request IDs, user IDs, raw URLs, prompts, and exception messages
as Prometheus labels. These can create high cardinality and increase
storage overhead. Request-specific information belongs in traces or
structured logs.

------------------------------------------------------------------------

## 2. Grafana Dashboards

The dashboards provide an operational view of the inference service.

### Service overview

-   Request throughput (requests per second)
-   Success and error rate
-   p50, p95, and p99 request latency
-   In-flight requests
-   CPU and memory utilisation
-   Service instance health

### Inference performance

-   Model execution latency
-   Queue wait time
-   Preprocessing and post-processing duration
-   Batch size distribution
-   Latency by model version
-   Inference timeout and failure counts

The objective is to identify performance changes quickly and narrow down
the affected part of the system.

------------------------------------------------------------------------

## 3. Distributed Tracing

Metrics show where a problem exists. Distributed traces help identify
what happened during an individual request.

A prediction request can be represented as a sequence of spans:

``` text
POST /predict
    │
    ├── validate_request
    │
    ├── preprocess
    │
    ├── queue_wait
    │
    ├── model_inference
    │
    └── postprocess
```

Each span records:

-   Operation name
-   Start time and duration
-   Trace and span IDs
-   Success or error status
-   Relevant attributes, such as model version

Trace context should be propagated across service boundaries using W3C
Trace Context where supported.

Sensitive information such as credentials, raw prompts, and personal
data should not be attached to spans.

------------------------------------------------------------------------

## 4. Request-Level Latency Analysis

A high p95 latency indicates a problem affecting a meaningful portion of
requests. A trace helps locate the expensive operation.

  Pipeline stage    What to investigate
  ----------------- --------------------------------------------
  API handling      Request processing overhead
  Preprocessing     Input validation and transformation
  Queue wait        Worker availability and request backlog
  Model execution   Inference runtime performance
  Post-processing   Output conversion and response preparation

For example:

If p95 request latency increases but model execution time remains
stable, the bottleneck may be queue wait, worker saturation, or
preprocessing.

This distinction is important: **end-to-end request latency is not the
same as model inference latency.**

------------------------------------------------------------------------

## 5. Failure and Overload Detection

The monitoring system uses multiple signals to detect abnormal
behaviour.

  -----------------------------------------------------------------------
  Condition               Signals                 Investigation
  ----------------------- ----------------------- -----------------------
  Increased failures      HTTP 5xx rate,          Application logs and
                          inference errors        recent deployments

  High latency            p95 and p99 latency     Trace spans and queue
                                                  wait

  Service overload        In-flight requests,     Worker capacity and
                          queue wait              traffic volume

  Resource exhaustion     CPU, memory, restarts   Resource limits and
                                                  memory usage

  Model timeout           Inference duration and  Model runtime and
                          timeout count           execution capacity
  -----------------------------------------------------------------------

### Example Prometheus alert rules

The following rules provide a starting point. Thresholds should be
adjusted based on the service's traffic profile and latency objectives.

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
          summary: "Inference API error rate exceeds 5%"

      - alert: HighRequestLatency
        expr: |
          histogram_quantile(
            0.95,
            sum by (le) (
              rate(http_request_duration_seconds_bucket[5m])
            )
          ) > 1
        for: 10m
        labels:
          severity: warning
        annotations:
          summary: "Inference API p95 latency exceeds 1 second"

      - alert: HighInferenceQueueWait
        expr: |
          histogram_quantile(
            0.95,
            sum by (le) (
              rate(inference_queue_wait_seconds_bucket[5m])
            )
          ) > 0.5
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "Inference queue wait p95 exceeds 500 ms"
```

These expressions assume the corresponding metrics are exported by the
application. Validate them in Prometheus before enabling notifications.

------------------------------------------------------------------------

## 6. Running Locally

### Prerequisites

-   Python 3.11+
-   Docker
-   Docker Compose

### Start the monitoring stack

``` bash
git clone <repository-url>
cd <repository-name>

docker compose up -d
```

Check the running containers:

``` bash
docker compose ps
```

View application logs:

``` bash
docker compose logs -f inference-api
```

### Local endpoints

  Service             URL
  ------------------- ----------------------------
  Inference API       http://localhost:8000
  API documentation   http://localhost:8000/docs
  Prometheus          http://localhost:9090
  Grafana             http://localhost:3000
  Tempo               http://localhost:3200

These are example local endpoints. Confirm the actual ports and service
names in `docker-compose.yml`.

Configure Prometheus and Tempo as Grafana data sources before using the
dashboards.

------------------------------------------------------------------------

## 7. Verification

After starting the services, verify the following:

-   [ ] Inference API health endpoint responds successfully.
-   [ ] `/metrics` exposes application metrics.
-   [ ] Prometheus reports the inference service target as `UP`.
-   [ ] Prediction requests increment the request counters.
-   [ ] Request latency is recorded in the histogram.
-   [ ] Traces appear in Tempo.
-   [ ] Grafana can display both metrics and traces.
-   [ ] A controlled test failure is visible in monitoring data.
-   [ ] Alert expressions return expected results.

Run load tests only in a controlled environment. Do not generate
overload against a shared or public service.

------------------------------------------------------------------------

## 8. Production Considerations

Before using the system in a production environment:

-   **Security:** Restrict access to monitoring endpoints and use
    authentication and TLS.
-   **Sampling:** Configure trace sampling according to traffic volume
    and debugging requirements.
-   **Retention:** Define retention policies for metrics and traces.
-   **Cardinality:** Keep Prometheus labels bounded.
-   **Reliability:** Ensure telemetry export failures do not block
    inference requests.
-   **Capacity:** Monitor collector queues, dropped telemetry, and
    storage growth.
-   **Privacy:** Do not export sensitive request payloads or
    credentials.
-   **Alerting:** Align alert thresholds with defined service-level
    objectives (SLOs).

------------------------------------------------------------------------

## Repository Structure

``` text
.
├── app/
│   ├── main.py
│   ├── inference.py
│   └── observability.py
│
├── monitoring/
│   ├── prometheus.yml
│   ├── alerts.yml
│   ├── otel-collector.yml
│   └── grafana/
│       ├── dashboards/
│       └── provisioning/
│
├── tests/
│   ├── test_health.py
│   └── test_metrics.py
│
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── README.md
```

This is a suggested layout. Keep only files and components that are
present in the implementation.

------------------------------------------------------------------------

## Future Improvements

-   GPU utilisation and GPU memory monitoring.
-   Model-version-level performance comparisons.
-   Load testing for throughput and tail latency.
-   SLO-based alerting and incident runbooks.
-   Trace and structured-log correlation.
-   Autoscaling based on queue depth and resource utilisation.

------------------------------------------------------------------------

## Summary

This project combines metrics, dashboards, and distributed tracing to
make an ML inference service easier to monitor and troubleshoot.

-   **Prometheus** tracks service and inference metrics.
-   **Grafana** visualises performance and operational health.
-   **OpenTelemetry and Tempo** provide request-level tracing.
-   **Alert rules** help identify failures, latency spikes, and overload
    conditions.

The result is a single observability workflow for understanding service
health, investigating slow requests, and identifying inference
bottlenecks.
