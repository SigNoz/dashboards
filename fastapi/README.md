# FastAPI Dashboard - OTLP

This dashboard shows the health of FastAPI services: request rate, 5xx error rate, 4xx errors, latency percentiles per route, the slowest endpoints, and the split of responses by status code.

It is built from the server spans that OpenTelemetry auto-instrumentation (`opentelemetry-instrumentation-fastapi`) creates for every HTTP request, so it needs traces only. No custom metrics or code changes are required.

## Sending data

Install the OpenTelemetry packages in your FastAPI app:

```bash
pip install opentelemetry-distro opentelemetry-exporter-otlp
opentelemetry-bootstrap -a install
```

Start the app through `opentelemetry-instrument`:

```bash
export OTEL_SERVICE_NAME=my-fastapi-service
export OTEL_RESOURCE_ATTRIBUTES=deployment.environment=production
export OTEL_EXPORTER_OTLP_ENDPOINT="https://ingest.<region>.signoz.cloud:443"
export OTEL_EXPORTER_OTLP_HEADERS="signoz-ingestion-key=<your-ingestion-key>"
export OTEL_TRACES_EXPORTER=otlp

opentelemetry-instrument uvicorn main:app --host 0.0.0.0 --port 8000
```

For self-hosted SigNoz, set `OTEL_EXPORTER_OTLP_ENDPOINT` to your collector (for example `http://localhost:4317`) and leave out the headers. Don't start uvicorn with `--reload`, because auto-instrumentation does not work with the reloader.

See the [FastAPI OpenTelemetry guide](https://signoz.io/blog/opentelemetry-fastapi/) for more detail.

## Variables

- `{{service_name}}`: the FastAPI service to show (`service.name`)
- `{{deployment_environment}}`: the environment to show (`deployment.environment`)

## Dashboard panels

Every panel uses server spans only (`kind_string = 'Server'`), so one span is one HTTP request. Child spans such as database calls, Redis calls and the ASGI `http receive` / `http send` spans are not counted. Panels group by span name (`METHOD /route`, for example `GET /jobs/{job_id}`), which works with both the old and the new OpenTelemetry HTTP semantic conventions.

- **Requests per second by route**: request rate for each route.
- **Server error rate (5xx) %**: share of requests that ended in an error. OpenTelemetry marks only 5xx responses as server errors, so 4xx responses are shown in their own panel.
- **Client errors (4xx) by status code**: rate of 4xx responses, split by status code (for example 404 and 422).
- **Latency p95 by route**: 95th percentile request duration for each route.
- **Slowest endpoints**: table of p50, p95 and p99 latency and request count for each route, sorted by p95.
- **Responses by status code**: share of all responses by HTTP status code.

## Screenshots

![FastAPI dashboard overview](assets/fastapi-overview.png)

![Latency and slowest endpoints](assets/fastapi-latency.png)

## Tested with

- FastAPI 0.111, Python 3.11
- OpenTelemetry Python SDK 1.46.2, auto-instrumentation 0.67b2 (`opentelemetry-instrumentation-fastapi`)
- SigNoz Cloud v0.155.0 (V2 dashboard schema)
