# Azure Cloud SOC — Full Technical Report

[← Back to the project overview](../README.md)

This document preserves the complete architecture, diagrams, attack maps, measurement windows, metrics, methodology, and limitations from the original README. The main README is intentionally concise for quick portfolio review.

# Building a SOC and Honeynet in Azure (Live Traffic)

![Cloud honeynet and SOC overview](https://imgur.com/1C89tdz.png)

> **Project context:** Historical Azure security lab (2023). The deliberately exposed baseline environment was used for observation; it is not a recommended production configuration.

## Project overview

This lab explored how Microsoft Azure and Microsoft Sentinel can centralize logs, visualize security activity, and support incident monitoring. I compared two separate 24-hour observation periods: an initially exposed honeynet and an environment with additional network and resource security controls.

**What this project demonstrates**
- Provisioning and documenting Azure infrastructure and security boundaries
- Centralizing Windows and Linux telemetry in a Log Analytics workspace
- Using Microsoft Sentinel for security alerts, incidents, and attack visualizations
- Comparing observed security metrics before and after hardening

## Lab architecture

The documented environment includes:

| Component | Purpose in this lab |
| --- | --- |
| Azure Virtual Network (VNet) | Network connecting lab resources |
| Network Security Groups (NSGs) | Control network access to virtual machines |
| Two Windows VMs and one Linux VM | Hosts generating Windows and Linux activity |
| Log Analytics workspace | Central location for collected log data |
| Microsoft Sentinel | Security monitoring, alerts, incidents, and visualizations |
| Azure Key Vault and Storage Account | Additional Azure resources included in the architecture |

### Before security hardening

![Azure architecture before security controls](https://imgur.com/ETNP0n5.png)

The original lab notes describe broadly accessible public endpoints, permissive NSGs, and disabled built-in VM firewalls during the baseline observation period.

### After security hardening

![Azure architecture after security controls](https://imgur.com/tWN49Z3.png)

The documented changes restricted NSG access to a designated administrative workstation, enabled built-in protections, and used private endpoints for other resources.

## Monitoring and validation approach

1. **Collect baseline telemetry:** Observe the initially exposed lab for 24 hours.
2. **Analyze activity:** Review Windows event logs, Linux syslog, Sentinel alerts/incidents, and network analytics.
3. **Apply security controls:** Restrict network exposure and protect resource endpoints as shown in the architecture.
4. **Collect follow-up telemetry:** Measure the same listed log categories over another 24-hour period.
5. **Compare observations:** Examine the recorded values and attack maps.

### Attack maps from the baseline observation

![NSG allowed inbound malicious flows](https://imgur.com/Sm7cwWE.png)

![Linux Syslog authentication failures](https://imgur.com/8aanTeT.png)

![Windows RDP and SMB authentication failures](https://imgur.com/HWKDfbe.png)

### After-hardening map observation

The original lab notes state that the map queries returned no results during the follow-up period. That is a statement about the recorded queries, **not proof that all malicious activity was absent**.

## Recorded security metrics

The original measurements are preserved below. The observation windows occurred on different dates, so these numbers are a comparison of recorded activity rather than a controlled experiment.

| Metric | Before hardening | After hardening |
| --- | ---: | ---: |
| SecurityEvent (Windows event logs) | 44,774 | 8,904 |
| Syslog (Linux event logs) | 2,689 | 1 |
| SecurityAlert (alerts triggered) | 4 | 0 |
| SecurityIncident (Sentinel incidents) | 160 | 0 |
| AzureNetworkAnalytics_CL (recorded network flows) | 3,799 | 0 |

**Before-hardening window (UTC):**
- Start: 2023-09-26T22:05:53.4115418Z
- End: 2023-09-27T22:05:53.4115418Z

**After-hardening window (UTC):**
- Start: 2023-10-01T11:53:51.230373Z
- End: 2023-10-02T11:53:51.230373Z

### Interpretation and limitations

The follow-up period recorded fewer security events, alerts, incidents, and network flows. This is consistent with reduced exposure after hardening, but the counts alone do not establish causation: the observation windows were on different dates, and user activity, traffic mix, or collection conditions could also affect the totals.

The README does not include every deployment command, rule configuration, query, or independent validation artifact required to reproduce the lab exactly. Its diagrams, screenshots, and recorded metrics document the work described.

## Reproducibility assets added

The repository now includes a KQL query pack in queries/ and a deployment and validation checklist in reproducibility-runbook.md. Query 00 preserves the exact historical UTC windows so the table row counts can be rechecked if the workspace still retains those records.

The runbook does not invent missing configuration. Exact original NSG rules, address ranges, Data Collection Rule definitions, Sentinel analytic-rule exports, and infrastructure-as-code were not present in the source repository and remain required for a full rebuild.

## Lessons demonstrated

- **Security boundaries:** NSGs, host firewalls, and private endpoints can change how lab resources are exposed.
- **Observability:** Centralized telemetry helps compare events across Windows, Linux, and network sources.
- **Evidence-based reporting:** Record monitoring windows and limitations alongside security metrics.

**Safety note:** Do not reproduce the intentionally exposed baseline on production or third-party infrastructure. Use an isolated, authorized test environment and remove cloud resources when the lab is complete.
