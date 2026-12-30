# Google BigQuery Dashboard

This dashboard shows how a Google Cloud project uses BigQuery: queries run, failed queries by error, data billed by statement type, cached queries, running and pending jobs, slots in use, stored data by dataset and table, and uploads. Filter every panel by `project_id`, and the Storage and Uploads sections by `dataset_id`.

The dashboard reads eight `bigquery.googleapis.com/*` metrics from Google Cloud Monitoring, collected with the `googlecloudmonitoring` receiver of the OpenTelemetry Collector. Google Cloud publishes the storage metrics about 3 hours late and the upload metrics about 6 hours late, so the dashboard opens on the last day.

For setup instructions, see [BigQuery Metrics Monitoring with OpenTelemetry Collector](https://signoz.io/docs/gcp-monitoring/bigquery/metrics/). For the panel list and a preview, see the [dashboard template page](https://signoz.io/docs/dashboards/dashboard-templates/bigquery-dashboard/).
