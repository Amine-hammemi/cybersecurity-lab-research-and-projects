---
title: Wazuh Raw Archive Collection and Indexing
type: technical-note
status: validated
---

# Wazuh Raw Archive Collection and Indexing

## Contents

- [[#Purpose and data path|Purpose and data path]]
- [[#Configuration changes|Configuration changes]]
- [[#Validation evidence|Validation evidence]]
- [[#Event ID 13 found in Discover|Event ID 13 found in Discover]]
- [[#Controlled Event ID 11 proof|Controlled Event ID 11 proof]]
- [[#Troubleshooting lessons|Troubleshooting lessons]]
- [[#Operational checklist|Operational checklist]]
- [[#Project navigation|Project navigation]]

---

## Purpose and data path

The investigation separated two questions: does the Manager archive received events, and does Filebeat index those archives?

```text
Windows event source
       ↓
Wazuh Agent → Wazuh Manager
                   ├── archives.json
                   └── Filebeat → Wazuh Indexer → Discover
```

| Output | What it contains | Main use |
|---|---|---|
| `archives.json` | Raw events received by the Manager, when JSON archiving is enabled | Collection checks and event hunting |
| `alerts.json` | Events that matched alert rules and met the alert threshold | Detection review and triage |

## Configuration changes

### Manager JSON archiving

- Configuration: `/var/ossec/etc/ossec.conf`
- Enabled: `<logall_json>yes</logall_json>`
- Kept: `<logall>no</logall>`
- Archive path: `/var/ossec/logs/archives/archives.json`

Backup, validation and restart used:

```bash
sudo cp /var/ossec/etc/ossec.conf /var/ossec/etc/ossec.conf.backup-project01
sudo /var/ossec/bin/wazuh-analysisd -t
sudo systemctl restart wazuh-manager
systemctl is-active wazuh-manager
```

### Filebeat archive indexing

- Configuration: `/etc/filebeat/filebeat.yml`
- Wazuh module: `archives.enabled: true`
- Alerts remained enabled.
- The installed module manifest identified `archives.json` as the source and `wazuh-archives-4.x-` as the index prefix.

```bash
sudo filebeat test config -c /etc/filebeat/filebeat.yml
sudo systemctl restart filebeat
sudo systemctl is-active filebeat
sudo filebeat test output
```

The configuration test returned `Config OK`; Filebeat was active and its output test reached the Indexer. These checks do not, by themselves, prove that a particular event was indexed.

## Validation evidence

| Check | Observed evidence | What it establishes | What it does not establish |
|---|---|---|---|
| Manager archive | Windows/Sysmon records in `archives.json` | Raw events were written locally | Filebeat indexed them |
| Filebeat registry | Archive input path and tracked offsets | Filebeat tracked the input | Every event was indexed |
| Index Management | `wazuh-archives-4.x-2026.11.22`, green/open | Archive index existed | A specific event was searchable |
| Document count | 799, later 888 (+89) | Documents were added during observation | All added documents came from the test |
| Discover | Sysmon Event ID 13 returned | Raw Sysmon data was searchable | Event was malicious or alerted |

The `wazuh-archives` data view used index pattern `wazuh-archives-4.x-*` and time field `timestamp`.

## Event ID 13 found in Discover

| Field | Observed value |
|---|---|
| Provider | `Microsoft-Windows-Sysmon` |
| Event ID | `13` — Registry value set |
| Image | `services.exe` |
| Process ID | `900` |
| Event type | `SetValue` |
| Registry target | `HKLM\System\CurrentControlSet\Services\UsoSvc\DelayedAutostart` |
| User context | `NT AUTHORITY\SYSTEM` |
| Event time | `2026-11-22 00:20:27 UTC` |

The event records a registry value operation. Event ID 13 alone does not establish malicious persistence; process context and surrounding events are required.

The local display was approximately 01:20:27, consistent with UTC+1. Normalize timestamps before correlating endpoint and Wazuh evidence.

## Controlled Event ID 11 proof

On 2026-11-24, a controlled file-creation event was identified in the Manager archive and Discover.

| Correlation field | Observed value |
|---|---|
| Event ID | `11` |
| Event Record ID | `17776` |
| Process ID | `5028` |
| Target | `%TEMP%\SOC-Project01-FileCreation-Test.txt` |
| Event time | `2026-11-24 19:33:39 UTC` |

The matching record exposed `ruleName`, `processGuid`, `processId`, `image`, `targetFilename` and `eventRecordID`. This validated the specific event across the archive and indexing path. It did not validate a custom alert or a complete investigation.

## Troubleshooting lessons

| Check | What it tells me | What it does not tell me |
|---|---|---|
| `wazuh-analysisd -t` | Manager configuration test passed | Events are indexed |
| `filebeat test config` | Filebeat configuration parses | Events are delivered |
| `filebeat test output` | Output connectivity/authentication works | Archive documents are published |
| `systemctl is-active filebeat` | Service is active | Indexing works end-to-end |
| Registry offsets | Filebeat tracks input progress | Every record was indexed |
| Index exists/count changes | Documents exist or are arriving | A specific event is searchable |
| Discover returns the event | That event is searchable | It is malicious or an alert |

Other troubleshooting observations:

- A missing Discover data view does not prove the underlying index is absent.
- The initial manual `curl` returned `401` because it lacked the configured HTTP authentication; Filebeat's output test authenticated successfully.
- `filebeat modules list` failed because module management expected a separate modules-path setting. That did not establish that the embedded `filebeat.modules` configuration was inactive.
- Archive data can grow faster than alerts. Monitor storage and retention; do not delete evidence before understanding the pipeline.

## Operational checklist

1. Confirm the event exists locally on Windows.
2. Confirm the Agent is connected and the event appears in the Manager archive.
3. Confirm archive ingestion is enabled in Filebeat.
4. Test Filebeat configuration and output separately.
5. Confirm the expected index exists.
6. Retrieve the specific event in Discover using provider, Event ID and a unique field or timestamp.
7. Record exactly what each check proves and what remains unverified.

## Project navigation

| Note | Use |
|---|---|
| [[README\|README]] | Project overview and documentation index |
| [[01 - Project Scope and Architecture\|01 - Scope and Architecture]] | Goal, lab architecture and scope |
| [[03 - PowerShell Logging and Wazuh Collection\|03 - PowerShell Logging and Wazuh Collection]] | PowerShell policy and Agent collection |
| [[04 - Validation Log\|04 - Validation Log]] | Detailed validation evidence |
| [[06 - Project Status and Next Milestones\|06 - Project Status and Next Milestones]] | Current phase and next actions |
| [[08 - Wazuh Components and Configuration Reference\|08 - Wazuh Components Reference]] | Component and configuration reference |
| [[09 - Commands\|09 - Commands]] | Commands used in this project |
