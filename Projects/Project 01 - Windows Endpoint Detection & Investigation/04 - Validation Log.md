---
title: Validation Log
type: project-evidence
status: partial
---

# Validation Log

> **Project:** Project 01 — Windows Endpoint Detection & Investigation  
> **Purpose:** Record validated telemetry, detection results, evidence and remaining limitations.  
> **Last updated:** 2026-11-28

## Contents

| Section                                                                           | Purpose                                 |
| --------------------------------------------------------------------------------- | --------------------------------------- |
| [[#Validation overview\|Validation overview]]                                          | Current status and project coverage     |
| [[#Windows endpoint baseline\|Windows endpoint baseline]]                           | Initial endpoint configuration          |
| [[#Raw archive collection and indexing\|Raw archive collection and indexing]]       | Wazuh archive pipeline                  |
| [[#1. Controlled Sysmon Event ID 11\|Sysmon Event ID 11]]                            | Controlled file-creation test           |
| [[#2. Controlled PowerShell Event ID 4104\|PowerShell Event ID 4104]]                | Script Block Logging test               |
| [[#3. PowerShell detection — built-in rule 91805\|PowerShell detection — Rule 91805]] | Built-in detection and alert validation |
| [[#Outstanding validation\|Outstanding validation]]                                 | Remaining project milestones            |

---

## Validation overview

### Current status

|Component|Status|Result|
|---|---|---|
|Windows endpoint and Wazuh Agent|Validated|Agent connected|
|Sysmon Event ID 1|Validated|Process telemetry visible locally|
|Raw archive collection|Validated|Events written to `archives.json`|
|Sysmon Event ID 13 indexing|Validated|Registry event searchable|
|Sysmon Event ID 11|Validated|File creation indexed end-to-end|
|PowerShell Event ID 4104|Validated|Script block indexed end-to-end|
|Built-in PowerShell rule 91805|Validated|Matching alerts found|
|Custom detection rules|Pending|Not yet implemented|
|Controlled suspicious-activity scenario|Pending|Not yet completed|
|Cross-source event correlation|Pending|Not yet completed|
|Complete incident investigation|Pending|Not yet completed|

### What has been demonstrated?

- Windows generates Sysmon and PowerShell telemetry.
    
- Wazuh Agent collects and forwards configured events.
    
- Wazuh Manager decodes events and writes raw archives.
    
- Filebeat forwards archive data to the Wazuh Indexer.
    
- Indexed events are searchable in Discover.
    
- A built-in Wazuh rule can match PowerShell script content and generate an alert.
    

### Telemetry and detection are different

```
Event generated on Windows
          |
          v
   Wazuh Agent collects it
          |
          v
   Wazuh Manager processes it
          |
          +--------------------+
          |                    |
          v                    v
    Raw archive          Rule evaluation
          |                    |
          v                    v
      Indexing           Alert generation
          |                    |
          v                    v
      Discover             alerts.json
```

A successful archive test proves collection and indexing. A successful detection test additionally requires a matching rule and an alert.

---

## Windows endpoint baseline

### Validated configuration

|Component|Observed state|
|---|---|
|Operating system|Windows 11 VM|
|Wazuh Agent service|Running|
|Sysmon|Installed and running|
|Sysmon Event ID 1|Process-creation records visible locally|
|PowerShell Operational channel|Enabled|
|Script Block Logging|Enabled (`EnableScriptBlockLogging = 1`)|
|Event ID 4104|Records present locally|

### Wazuh collection checks

The following provider events became searchable in Wazuh:

**Sysmon**

```
data.win.system.providerName:
"Microsoft-Windows-Sysmon"
```

**PowerShell**

```
data.win.system.providerName:
"Microsoft-Windows-PowerShell"
```

A PowerShell collection block was added to the Windows Agent configuration, followed by an Agent restart.

### Earlier local-only PowerShell test

A controlled script block containing the marker `SOC-Project01-4104-Test` was found in the local Windows Event Log.

**Limitation:** That specific marker was not confirmed in a corresponding Wazuh archive document. The later November 28 test independently established end-to-end Event ID 4104 collection and indexing.

---

## Raw archive collection and indexing

<text color="secondary" weight="medium" size="xs">VALIDATION DATE · 2026-11-22</text>

### Configuration

|Component|Configuration|
|---|---|
|Wazuh Manager|`<logall_json>yes</logall_json>`|
|Standard log generation|`<logall>no</logall>`|
|Archive file|`/var/ossec/logs/archives/archives.json`|
|Filebeat archive ingestion|`archives.enabled: true`|
|Archive data view|`wazuh-archives`|
|Index pattern|`wazuh-archives-4.x-*`|
|Time field|`timestamp`|

### Validation evidence

- Windows/Sysmon records were found in `archives.json`.
    
- Filebeat configuration test returned `Config OK`.
    
- Filebeat service was active after restart.
    
- `filebeat test output` verified Indexer connectivity, TLS and authentication.
    
- The archive index was visible in Discover.
    

### Index verification

|Check|Observed result|
|---|---|
|Index|`wazuh-archives-4.x-2026.11.22`|
|Index health|Green|
|Initial document count|799|
|Later document count|888|
|Document count increase|89|
|Data view|`wazuh-archives`|

A Sysmon Event ID 13 document was retrieved in Discover. It showed `services.exe` setting the `UsoSvc\DelayedAutostart` registry value.

**Result:** Raw Sysmon event indexing and search were validated.

> Filebeat registry state confirms that an input was tracked. It does not independently prove that every event was successfully indexed.

---

## 1. Controlled Sysmon Event ID 11

<text color="secondary" weight="medium" size="xs">VALIDATION DATE · 2026-11-24</text>

### Objective

Validate a controlled file-creation event across the complete Wazuh raw telemetry pipeline.

### Test procedure

1. Backed up the original Sysmon Modular configuration.
    
2. Added a narrowly scoped `TargetFilename` inclusion rule inside the existing `FileCreate` group.
    
3. Used this test filename:
    

```
SOC-Project01-FileCreation-Test.txt
```

4. Validated the XML configuration with PowerShell.
    
5. Reloaded the Sysmon configuration.
    
6. Confirmed that the rule appeared under `FileCreate`.
    

### Test issue and correction

The first test did not generate the expected event because the file already existed. `Set-Content` overwrote it instead of creating a new file.

The test was corrected by removing the existing file and creating a fresh one with `New-Item`.

The expected Event ID 11 then appeared locally.

### Correlated evidence

|Field|Observed value|
|---|---|
|Provider|`Microsoft-Windows-Sysmon`|
|Channel|`Microsoft-Windows-Sysmon/Operational`|
|Event ID|`11` — FileCreate|
|Event Record ID|`17776`|
|Process|`powershell.exe`|
|Process ID|`5028`|
|Target|`%TEMP%\SOC-Project01-FileCreation-Test.txt`|
|Wazuh decoder|`windows_eventchannel`|
|Event time (UTC)|`2026-11-24 19:33:39`|

The event was found in both Windows local event evidence and Wazuh archives.

### Validated pipeline

```
New file created
       |
       v
Sysmon Event ID 11
       |
       v
Wazuh Agent
       |
       v
Wazuh Manager
       |
       v
archives.json
       |
       v
Filebeat
       |
       v
Wazuh Indexer
       |
       v
Discover
```

**SUCCESS** **Raw telemetry collection and indexing validated.**

**Not demonstrated:** custom alert generation, malicious intent or a complete investigation.

---

## 2. Controlled PowerShell Event ID 4104

<text color="secondary" weight="medium" size="xs">VALIDATION DATE · 2026-11-28</text>

### Objective

Validate PowerShell Script Block Logging from the Windows endpoint through Wazuh raw archives and Discover.

### Configuration

|Setting|Observed value|
|---|---|
|Registry path|`HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging`|
|`EnableScriptBlockLogging`|`1`|
|PowerShell Operational channel|Enabled|
|Existing Event ID 4104 records|Present|

### Controlled test

A harmless PowerShell script generated a unique validation marker:

```
Soc4104-Validation-20261128-075339
```

The corresponding script block was found in the local PowerShell Operational log.

### Evidence

|Field|Observed value|
|---|---|
|Provider|`Microsoft-Windows-PowerShell`|
|Event ID|`4104`|
|Event Record ID|`1616`|
|ScriptBlock ID|`22e42299-d0ec-423b-9ee9-d10baf801298`|
|Process ID|`6172`|
|Channel|`Microsoft-Windows-PowerShell/Operational`|
|Windows event time (UTC)|`2026-11-28T06:53:39.1898809Z`|
|Archive index|`wazuh-archives-4.x-2026.11.28`|

### Important indexed fields

```
data.win.system.eventID
data.win.system.eventRecordID
data.win.system.systemTime
data.win.system.channel
data.win.system.processID
data.win.eventdata.scriptBlockText
data.win.eventdata.scriptBlockId
agent.name
agent.id
```

### Timestamp interpretation

|Field|Meaning|
|---|---|
|`data.win.system.systemTime`|Original Windows event timestamp|
|`@timestamp` / `timestamp`|Wazuh-side timestamp|

For event chronology and cross-source correlation, prefer the original Windows event time when it is available.

**SUCCESS** **PowerShell Event ID 4104 collection and indexing validated.**

**Not demonstrated:** malicious PowerShell detection or complete correlation with Sysmon and other Windows event sources.

---

## 3. PowerShell detection — built-in rule 91805

<text color="secondary" weight="medium" size="xs">VALIDATION DATE · 2026-11-28</text>

### Objective

Determine whether Wazuh can generate an alert when PowerShell script-block content matches a built-in detection rule.

### Controlled test

The test script assigned the command name to a string:

```
$test = 'Get-ADComputer'
Write-Output $test
```

**Important:** This does not execute `Get-ADComputer`. It only places the command name in the script-block content.

### Detection result

Four matching alerts were found in:

```
/var/ossec/logs/alerts/alerts.json
```

|Field|Observed result|
|---|---|
|Event ID|`4104`|
|Wazuh rule ID|`91805`|
|Rule level|`3`|
|Rule description|PowerShell script matching `Get-ADComputer`|
|MITRE technique|`T1018`|
|MITRE tactic|Discovery|
|Decoder|`windows_eventchannel`|
|Agent|`win11`|

Matching alert timestamps (UTC):

- `2026-11-28T18:26:00.639+0000`
    
- `2026-11-28T18:27:16.894+0000`
    
- `2026-11-28T19:11:01.902+0000`
    
- `2026-11-28T19:24:06.114+0000`
    

### Why the first alert searches were misleading

The initial searches looked for the script content inside `full_log`. However, the matching alerts did not contain that field.

The investigation established that:

- Built-in parent rule `91802` includes the `no_full_log` option.
    
- Rule `91805` is a descendant of that rule.
    
- The original full log is therefore omitted from the alert.
    
- Decoded event fields remain available, including `data.win.eventdata.scriptBlockText`.
    

The correct search field was:

```
data.win.eventdata.scriptBlockText
```

This is an important distinction:

|File|Main purpose|
|---|---|
|`archives.json`|Raw archived event records|
|`alerts.json`|Events that matched Wazuh alert rules|

The absence of `full_log` in an alert does not mean that no alert was generated.

### Detection result

**SUCCESS** **Built-in PowerShell rule matching and alert generation validated.**

**What this proves:**

- Event ID 4104 reached the Wazuh Manager.
    
- Rule `91805` matched the script-block content.
    
- Wazuh generated alerts with rule metadata and MITRE mapping.
    
- The decoded script content remained searchable even though `full_log` was omitted.
    

**What this does not prove:**

- `Get-ADComputer` was executed.
    
- Active Directory systems were enumerated.
    
- Actual remote system discovery occurred.
    
- The activity was malicious.
    

This was a string-based detection test, not a complete simulation of Discovery behaviour.

---

## Outstanding validation

The next phase should move from basic telemetry validation toward detection engineering and investigation.

|Priority|Task|Status|
|---|---|---|
|1|Design a controlled suspicious-activity scenario|Pending|
|2|Identify expected Sysmon and Windows event telemetry|Pending|
|3|Develop custom Wazuh detection rules|Pending|
|4|Validate alert accuracy and false positives|Pending|
|5|Correlate process, PowerShell and file events|Pending|
|6|Build a chronological investigation timeline|Pending|
|7|Produce an evidence-based incident report|Pending|

### Next milestone

**Detection Engineering and Controlled Activity Simulation**

The objective is to move beyond confirming that events are collected.

Wazuh should identify a defined behaviour, generate an appropriate alert, and provide enough structured evidence for an analyst to investigate what happened.

---

> **Validation principle:** Event collection proves visibility. Rule matching proves detection logic. Correlated evidence supports investigation. These are separate stages and should be validated independently.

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
