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

## Why it matters

The project demonstrates how to centralize security data, review cloud exposure, validate changes against observed metrics, and communicate the limits of available evidence.

**What I'd improve next:** Reproduce the environment with Terraform, automate validation, and add repeatable security monitoring checks. These are future improvements, not completed work.

## Detailed documentation

**[View architecture diagrams, attack maps, complete metrics, observation dates, and lessons learned](docs/technical-report.md).**

*This was an authorized learning lab—not a production security incident or evidence of measured business savings. Do not expose live systems to recreate the baseline.*
