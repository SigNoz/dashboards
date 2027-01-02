# pytest Test Runs Dashboard - OTLP

This dashboard shows slow, failing and fixture-heavy tests from pytest runs traced with [pytest-opentelemetry](https://pypi.org/project/pytest-opentelemetry/). It answers the questions `pytest --durations` can't answer from a single run: which tests are slow over many runs (p95, not one sample), which failures are deterministic and which are flaky, what session-scoped fixtures cost, and whether one pytest-xdist worker is holding up the whole run. Every panel uses the Query Builder on trace attributes; no custom metrics are needed. Pick the test suite with the `service_name` variable.

## Sending traces

```bash
pip install pytest-opentelemetry opentelemetry-exporter-otlp

export OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4317   # your SigNoz collector
export OTEL_EXPORTER_OTLP_INSECURE=true
export OTEL_SERVICE_NAME=my-project-tests                  # shows up in the service_name variable
export OTEL_EXPORTER_OTLP_TIMEOUT=2                        # seconds; keeps a run from stalling if the collector is down

pytest --export-traces
```

Without `--export-traces` the plugin creates spans but sends nothing. For SigNoz Cloud, set `OTEL_EXPORTER_OTLP_ENDPOINT=https://ingest.<region>.signoz.cloud:443` and `OTEL_EXPORTER_OTLP_HEADERS=signoz-ingestion-key=<your-ingestion-key>`. In CI, export only when the endpoint secret is set: secrets are empty on pull requests from forks, and the exporter then retries `localhost:4317` until it times out.

Each pytest session is one trace. The spans this dashboard uses:

| Span | Attributes | Used for |
|---|---|---|
| Session root | `pytest.span_type = run` | run count, run duration |
| One per test, named by node ID | `pytest.span_type = test`, `pytest.nodeid`, error status | slowest and failing tests |
| `<test>::setup`, `::call`, `::teardown` | `pytest.span_type = test` | excluded, so each test counts once |
| `<fixture> setup` / `<fixture> teardown` | `pytest.span_type = fixture`, `pytest.fixture_scope` | fixture cost |
| `test worker gw0`, `gw1`, ... (pytest-xdist) | span name | worker busy time |

## Variables

- `{{service_name}}`: the test suite's `service.name` (`OTEL_SERVICE_NAME` of the pytest run). Multiple values and "All" are allowed.

## Dashboard panels

- **Test runs**: pytest sessions in the time range.
- **Run duration p95**: p95 wall-clock time of a whole session.
- **Test executions**: tests executed (one span per test, phases excluded).
- **Failed test executions**: test spans with error status.
- **Run duration**: session wall-clock time over time, by service.
- **Slowest tests (p95)**: p50, p95, max and executions per `pytest.nodeid`, so parametrized cases stay separate. A p95 several times the p50 usually means the test waits on the network or on shared state.
- **Failing tests**: failures per test. Compare with how many times that test ran in the same range (filter Test executions by `pytest.nodeid`): a test that fails every time it runs is broken, one that fails some of the time is flaky.
- **Fixture cost**: total time, p95 and calls per fixture setup/teardown and scope. A session-scoped fixture's teardown runs after the last test; `pytest --durations` charges it to that test, the trace keeps it separate.
- **pytest-xdist worker busy time**: one row per run and worker. If the longest worker is about twice the shortest, the run waits on one worker; try `--dist worksteal`.

## Screenshots

Overview, 27 runs of the [httpx](https://github.com/encode/httpx) test suite:

![Overview](assets/overview.png)

pytest-xdist workers for one `-n 4` run of the [attrs](https://github.com/python-attrs/attrs) test suite (default `--dist load`): one worker busy for 6.08 s while the other three finish in 3.3–4.4 s.

![pytest-xdist workers](assets/xdist-workers.png)
