# Cloud SOC reproducibility runbook

## Scope

This runbook turns the 2023 Cloud SOC lab notes into a repeatable checklist. It does not claim that the original Azure tenant can still be recreated exactly: the repository does not contain Terraform/Bicep, exact NSG rule exports, Data Collection Rule definitions, Sentinel analytic-rule exports, or every original KQL query.

The original lab included a VNet, NSGs, two Windows VMs, one Linux VM, a Log Analytics workspace, Microsoft Sentinel, Key Vault, and Storage. The original observation windows and metrics are preserved in technical-report.md.

## Safety and cost controls

- Use a dedicated subscription and isolated resource group.
- Do not expose RDP, SSH, or other management ports to the public internet.
- Do not disable host firewalls or copy the original permissive baseline into a shared or production network.
- Use synthetic accounts and non-sensitive data.
- Set a budget alert before deploying VMs or enabling Sentinel ingestion.
- Log Analytics ingestion, Sentinel data analysis, VM runtime, storage, and network analytics can incur charges.
- Record the resource group name and deployment date so cleanup is complete.

## Rebuild checklist

### 1. Create the resource foundation

Record the following values before deploying:

| Item | Value to record |
| --- | --- |
| Subscription and tenant alias | |
| Resource group and Azure region | |
| VNet address space and subnet prefixes | |
| NSG names and subnet/NIC associations | |
| Admin source IP/CIDR | |
| Windows VM and Linux VM private addresses | |
| Log Analytics workspace name and retention | |
| Sentinel workspace association | |
| Key Vault and Storage private endpoint settings | |

The original repository does not contain the exact address ranges or complete NSG rule exports. Do not infer them from the diagrams; record the values from the authorized deployment you create.

### 2. Deploy and protect the virtual machines

- Create the Windows and Linux test VMs in the isolated VNet.
- Restrict inbound management traffic to a known admin source or use Azure Bastion/another approved private access method.
- Keep host firewalls enabled.
- Use separate least-privilege identities and avoid shared administrator credentials.
- Record VM image, OS version, patch level, and agent versions.

### 3. Connect telemetry to Log Analytics

- Create a Log Analytics workspace and record its retention and region.
- Install and configure Azure Monitor Agent on each VM.
- Create Data Collection Rules for the Windows Security Event channel and Linux Syslog facilities/severities required by the lab.
- Associate each DCR with the correct VM.
- Confirm data is arriving in SecurityEvent and Syslog before starting a measurement window.

### 4. Configure Microsoft Sentinel

- Enable Microsoft Sentinel on the Log Analytics workspace.
- Enable the required data connectors and confirm their connection status.
- Export or document every analytic rule used in the lab: query, schedule, lookup period, severity, entity mappings, incident creation setting, and suppression settings.
- Record the exact workbook and attack-map queries used for the original screenshots. Those definitions are not currently in this repository.

### 5. Configure network analytics

- Enable Network Watcher for the selected region.
- Configure the appropriate NSG flow logs and Traffic Analytics destination for the lab.
- Confirm that AzureNetworkAnalytics_CL receives records before relying on query 05.
- Record the flow-log version, aggregation interval, storage destination, and workspace association.

### 6. Run a safe observation period

- Record the UTC start and end times before collecting data.
- Keep the same VM roles, data sources, DCR settings, and query definitions throughout the period.
- Run the KQL files in the queries directory.
- Save redacted query results, alert/incident summaries, and configuration exports.
- Record ingestion gaps, agent restarts, rule changes, and other conditions that could affect counts.

### 7. Apply hardening and measure again

- Restrict NSG rules to the approved admin source and required application traffic.
- Keep host firewalls enabled.
- Use private endpoints for supported resources where appropriate.
- Record each change and its deployment timestamp.
- Repeat the same observation duration and queries. Do not change the data collection configuration between comparison windows unless the change is documented.

## KQL query pack

Start with queries/00-recorded-observation-window-counts.kql to attempt to reproduce the original table row counts if the historical data is still retained. Use the remaining queries for failed Windows logons, Linux authentication failures, Sentinel alerts/incidents, and network flow volume.

The recorded windows are:

- Before: 2023-09-26 22:05:53.4115418 UTC through 2023-09-27 22:05:53.4115418 UTC.
- After: 2023-10-01 11:53:51.230373 UTC through 2023-10-02 11:53:51.230373 UTC.

The original report records different dates for the two windows. The counts are observational and do not prove the security controls alone caused the change.

## Evidence to retain

- Sanitized architecture and network diagrams.
- Terraform/Bicep or resource export files for the resources actually deployed.
- NSG rules, subnet associations, private endpoint configuration, and host firewall state.
- DCR definitions and VM association records.
- Sentinel connector status and analytic-rule exports.
- KQL text, UTC time windows, and redacted result exports.
- Before/after screenshots with the query and time range visible.
- Cleanup confirmation and cost review.

## Cleanup

Stop/deallocate VMs when not actively testing. When the lab is complete, remove the dedicated resource group after confirming it contains no resources that must be retained. Verify that related workspaces, storage accounts, private endpoints, flow-log resources, and Sentinel content are removed or intentionally retained.
