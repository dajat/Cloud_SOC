# Azure Cloud SOC and Honeynet

![Azure Cloud SOC lab overview](https://imgur.com/1C89tdz.png)

**Azure VMs · Microsoft Sentinel · Log Analytics · NSGs · Security Monitoring**

## Business problem

Exposed cloud systems can attract unwanted traffic, while fragmented logs make security activity difficult to investigate. This **historical Azure lab (2023)** explored how centralized monitoring and tighter access controls can help assess that risk.

**Objective:** Compare documented security activity in a deliberately exposed honeynet with activity observed after applying stronger network and resource protections.

## Approach and solution

I configured an Azure honeynet with **two Windows VMs, one Linux VM, a virtual network, NSGs, and a Log Analytics workspace** connected to Microsoft Sentinel.

I first collected 24 hours of baseline telemetry, reviewed Windows/Linux events, security incidents and network analytics, and inspected attack-map visualizations. I then documented the application of more restrictive NSG and firewall settings and private endpoints, followed by another 24-hour observation period.

## Results and evidence

| Recorded metric | Before | After |
| --- | ---: | ---: |
| Security incidents | 160 | 0 |
| Security alerts | 4 | 0 |
| Network analytics flows | 3,799 | 0 |
| Windows security events | 44,774 | 8,904 |

The second period recorded less activity across the listed categories. **Because the windows occurred on different dates, this comparison does not prove that the controls alone caused the changes.** The original report also records Linux syslog counts and the exact UTC measurement windows.

## Reproducibility resources

The repository now includes a KQL query pack for Windows failed logons, Linux authentication failures, Sentinel alerts/incidents, network analytics volume, and the exact historical observation windows where data is still retained.

The [reproducibility runbook](docs/reproducibility-runbook.md) documents the resource setup, telemetry collection, Sentinel configuration, safe hardening sequence, evidence to retain, and cleanup. The runbook also identifies missing original artifacts: full infrastructure-as-code, exact NSG rule exports, DCR definitions, and Sentinel analytic-rule exports.

- [KQL query pack](queries/README.md)
- [Reproducibility runbook](docs/reproducibility-runbook.md)
- [Full technical report](docs/technical-report.md)

## Why it matters

The project demonstrates how to centralize security data, review cloud exposure, validate changes against observed metrics, and communicate the limits of available evidence.

*This was an authorized learning lab—not a production security incident or evidence of measured business savings. Do not expose live systems to recreate the baseline.*
