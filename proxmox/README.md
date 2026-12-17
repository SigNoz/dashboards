# Proxmox VE Dashboard

This dashboard shows the health of Proxmox VE nodes, the VMs and containers that run on them, and their storage. It covers node CPU, load, memory, swap, network traffic, and root file system usage; CPU, memory, disk I/O, network traffic, and pressure for each guest; and the used share and free space of each storage.

The dashboard reads the `proxmox_node_*`, `proxmox_vm_*`, and `proxmox_storage_*` metrics that the built-in OpenTelemetry metric server of Proxmox VE 9.0 and newer sends over OTLP/HTTP. Every metric carries the `proxmox.cluster` and `proxmox.node` resource attributes, which the dashboard variables use.

For setup instructions, see the [Proxmox VE metrics guide](https://signoz.io/docs/metrics-management/opentelemetry-proxmox-metrics/). For the panel list and a preview, see the [dashboard template page](https://signoz.io/docs/dashboards/dashboard-templates/proxmox-dashboard/).
