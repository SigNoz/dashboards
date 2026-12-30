# Ollama Dashboard

This dashboard shows how your applications use Ollama: tokens, requests, models, error rate, and duration, by service and SDK language. It also lists the latest failed requests and the logs of the selected services.

It reads the traces, metrics, and logs that your application sends through OpenTelemetry. The trace panels count only calls to Ollama. Use the `service_name`, `language`, and `llm_model` variables to filter the dashboard.

For setup instructions, see the [Ollama monitoring guide](https://signoz.io/docs/ollama-monitoring/). For the panel list and a preview, see the [dashboard template page](https://signoz.io/docs/dashboards/dashboard-templates/ollama-dashboard/).
