---
title: Project 01 - Windows Endpoint Detection & Investigation
type: project
status: in-progress
---

# Project 01 - Windows Endpoint Detection & Investigation

## Contents

- [[#Project goal|Project goal]]
- [[#Lab components|Lab components]]
- [[#Current lab network|Current lab network]]
- [[#Project navigation|Project documentation]]
- [[#Completion criteria|Completion criteria]]
- [[#Evidence discipline|Evidence discipline]]

---

## Project goal

Build and validate a small SOC-style detection and investigation workflow using a Windows 11 endpoint, Sysmon, PowerShell logging, and Wazuh.

The objective is to learn how to:
- Generate controlled endpoint activity.
- Collect useful Windows telemetry.
- Forward endpoint events to Wazuh.
- Search and inspect events.
- Correlate process execution with script activity.
- Develop and validate detection logic.
- Investigate an alert using evidence and document a defensible conclusion.

This project is not complete yet. The current work has established the endpoint telemetry foundation. Detection engineering, a complete attack simulation, correlation, investigation, and the final incident report remain.

## Lab components

| Component | Role |
|---|---|
| Windows 11 VM (`win11`) | Monitored endpoint |
| Sysmon | Detailed Windows system activity telemetry |
| Wazuh Agent | Collects configured Windows event channels and forwards events |
| Wazuh Manager | Receives events, decodes them, evaluates rules |
| Wazuh Indexer | Stores searchable data |
| Wazuh Dashboard | Search, alert review, and investigation interface |
| Kali Linux VM | Available for later controlled testing; not required for the initial local baseline |

## Current lab network

The VMs use a dedicated libvirt network. In this public copy, its subnet is represented by the documentation-only placeholder `192.0.2.0/24`; it is not the live lab subnet. Kali, Wazuh, and Windows 11 each have one virtual NIC connected to the dedicated network. The inspected libvirt definition had no `<forward>` element.

The host is connected to this virtual network, so do not describe this as isolation from the host. Do not publish real MAC addresses, home-network details, credentials, or private host information.

## Project navigation

| Note | Use |
|---|---|
| [[README\|README]] | Project overview and documentation index |
| [[01 - Project Scope and Architecture\|01 - Scope and Architecture]] | Goal, lab architecture and scope |
| [[02 - Windows Telemetry Sources\|02 - Windows Telemetry Sources]] | Event sources and field meaning |
| [[03 - PowerShell Logging and Wazuh Collection\|03 - PowerShell Logging and Wazuh Collection]] | PowerShell policy and Agent collection |
| [[04 - Validation Log\|04 - Validation Log]] | Test evidence and results |
| [[05 - Investigation Methodology and Learning Plan\|05 - Investigation Methodology and Learning Plan]] | Learning track and investigation workflow |
| [[06 - Project Status and Next Milestones\|06 - Project Status and Next Milestones]] | Current phase and next actions |
| [[07 - Wazuh Raw Archive Collection and Indexing\|07 - Raw Archive Collection and Indexing]] | Archive pipeline investigation |
| [[08 - Wazuh Components and Configuration Reference\|08 - Wazuh Components Reference]] | Wazuh architecture, files, decoders and rules |
| [[09 - Commands\|09 - Commands]] | Project operational commands |

## Completion criteria

The project can be considered complete when I can demonstrate and document:
1. A controlled, repeatable endpoint activity scenario.
2. Relevant Windows and Sysmon telemetry.
3. Successful Wazuh collection and searchable evidence.
4. A detection rule with a clear rationale and test results.
5. An investigation that correlates events into a timeline.
6. A reasoned classification supported by evidence.
7. A concise incident report and sanitized public portfolio documentation.

## Evidence discipline

I distinguish between:
- **Configured:** a setting or component has been installed or configured.
- **Locally validated:** the endpoint itself generated the expected telemetry.
- **Collection validated:** the event is visible in Wazuh.
- **Detection validated:** a rule generated the expected alert.
- **Investigation validated:** I can explain the event sequence and support a conclusion with evidence.

I do not claim a later stage merely because an earlier stage succeeded.
