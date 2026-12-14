# Prometheus Node Exporter Dashboard

This dashboard shows the health of one Linux host: CPU and load, memory, OOM kills, disk throughput and IOPS, filesystem and inode usage, and network traffic. Pick a scrape job with the `service.name` variable, then a host with the `service.instance.id` variable.

The dashboard reads the `node_*` metrics that [Prometheus Node Exporter](https://github.com/prometheus/node_exporter) exposes. The OpenTelemetry Collector Prometheus receiver scrapes them and maps the Prometheus `job` and `instance` labels to `service.name` and `service.instance.id`.

For setup instructions, see [Send Node Exporter metrics to SigNoz](https://signoz.io/docs/metrics-management/opentelemetry-node-exporter-metrics/). For the panel list and a preview, see the [dashboard template page](https://signoz.io/docs/dashboards/dashboard-templates/node-exporter-dashboard/).
