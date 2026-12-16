# Home SOC Lab · Microsoft Sentinel

![Microsoft Sentinel](https://img.shields.io/badge/Microsoft%20Sentinel-0078D4?style=flat&logo=microsoft&logoColor=white)
![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat&logo=kalilinux&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![VirtualBox](https://img.shields.io/badge/VirtualBox-183A61?style=flat&logo=virtualbox&logoColor=white)

This lab follows Windows security events from a local virtual machine to Microsoft Sentinel. It documents the Azure Arc connection, verifies that the host reports a heartbeat and examines a high-volume event alert using Kusto Query Language (KQL).

## Architecture

![Lab architecture showing the Windows VM and Azure monitoring path](Screenshots/soc_lab_architecture.png)

The lab uses VirtualBox, Windows 11 Enterprise and a separate Kali Linux VM. Azure Arc connects the Windows host to Azure. Azure Monitor Agent collects events for analysis in Microsoft Sentinel.

## Evidence

| Step | What to inspect |
| --- | --- |
| [Azure Arc connection](Screenshots/azure-arc.png) | Check the Windows host's connection status. |
| [Agent heartbeat](Screenshots/heartbeat.png) | Confirm that the agent is reporting. A heartbeat alone does not establish Security log coverage. |
| [KQL results](Screenshots/kql-brute-force-detection.png) | Identify the host and minute with elevated event volume. |
| [Incident dashboard](Screenshots/incidents-dashboard.png) | Review the incident severity and timeline. |

## What the query measures

```kql
Event
| where EventLog == "Security"
| summarize count() by Computer, bin(TimeGenerated, 1m)
| where count_ > 10
```

The query returns host-minute pairs with more than ten Windows Security log records. The lab incident was labeled **Brute Force Detection - High Security Events** and assigned high severity. The query counts all Security events, so the alert alone cannot establish repeated authentication failures or a successful compromise.

## Triage checklist

1. Confirm that the expected host sent Security events during the alert window.
2. Review event IDs, account names, source addresses and sign-in outcomes for the same period.
3. Compare the spike with normal activity on that host and document benign explanations.
4. Record the supporting evidence, confidence level and next action before closing or escalating the incident.

## Lessons learned

The most important distinction in this lab is between data collection, alerting and investigation. A connected host demonstrates onboarding. A query result identifies an event pattern. The underlying records determine what the analyst can conclude.
