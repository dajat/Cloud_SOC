# Cloud SOC KQL query pack

Run these queries from the Log Analytics workspace connected to the lab's Microsoft Sentinel instance.

| File | Purpose | Required table |
| --- | --- | --- |
| 00-recorded-observation-window-counts.kql | Re-count rows in the exact historical before/after UTC windows | SecurityEvent, Syslog, SecurityAlert, SecurityIncident, AzureNetworkAnalytics_CL |
| 01-windows-failed-logons.kql | Review Windows failed logon events (Event ID 4625) | SecurityEvent |
| 02-linux-authentication-failures.kql | Find common SSH/PAM authentication failure messages | Syslog |
| 03-sentinel-alerts.kql | Review recent Sentinel alerts | SecurityAlert |
| 04-sentinel-incidents.kql | Summarize recent incident records by severity and status | SecurityIncident |
| 05-network-analytics-volume.kql | Trend recorded network analytics rows by hour | AzureNetworkAnalytics_CL |

## Important notes

- The historical windows are preserved in query 00 from the technical report. The data may no longer be retained in the original workspace.
- The historical metrics are table row counts. SecurityIncident rows can represent incident updates; a row count is not necessarily the same as a count of unique incidents.
- AzureNetworkAnalytics_CL is a custom table and is available only when the relevant Network Watcher Traffic Analytics configuration is connected to the workspace.
- Column availability and data shape depend on the configured data connector, agent, and workspace schema. If a table or column is unavailable, inspect the workspace schema and update the query to match the deployed connector.
- A zero-result query means no matching rows were returned for that query and time range. It does not prove that no malicious activity occurred.
- These queries are investigation starting points, not a complete detection strategy. Add approved analytic rules, entity mappings, severity settings, and alert tuning before operational use.
