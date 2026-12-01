---
title: Wazuh Components and Configuration Reference
type: reference
status: maintained
---

---

# Wazuh Components and Configuration Reference

This note is my reference for the Wazuh components and files I use in Project 01. Instead of searching through old terminal sessions every time I forget what a file does, I can come here to understand its role, locate it, and find the commands used to inspect it.

## Contents

- [[#1. Wazuh architecture|1. Wazuh architecture]]
- [[#2. Event processing flow|2. Event processing flow]]
- [[#3. Wazuh Manager configuration|3. Wazuh Manager configuration]]
- [[#4. Archives and alerts|4. Archives and alerts]]
- [[#5. Decoders|5. Decoders]]
- [[#6. Rules and the ruleset directory|6. Rules and the ruleset directory]]
- [[#7. Local rules|7. Local rules]]
- [[#8. Rule matching and parent-child relationships|8. Rule matching and parent-child relationships]]
- [[#9. Filebeat and the Indexer|9. Filebeat and the Indexer]]
- [[#10. Wazuh logtest|10. Wazuh logtest]]
- [[#11. Investigation workflow|11. Investigation workflow]]
- [[#12. Important paths|12. Important paths]]
- [[#13. Lessons from Project 01|13. Lessons from Project 01]]

---

## 1. Wazuh architecture

Wazuh is made up of several components. Each one has a different responsibility.

| Component       | Main responsibility                                                       |
| --------------- | ------------------------------------------------------------------------- |
| Wazuh Agent     | Collects configured endpoint events and forwards them to the Manager      |
| Wazuh Manager   | Receives, decodes, and analyzes events using rules                        |
| Decoders        | Extract fields and structure information from incoming events             |
| Rules           | Evaluate decoded events and determine whether they should generate alerts |
| Filebeat        | Forwards configured Wazuh log files to the Indexer                        |
| Wazuh Indexer   | Stores and indexes data for searching                                     |
| Wazuh Dashboard | Provides the interface for searching events and investigating alerts      |

### Architecture in this lab

```
Windows 11
  |
  | Windows Event Logs
  | Sysmon
  | PowerShell Operational
  v
Wazuh Agent
  |
  | Event forwarding
  v
Wazuh Manager
  |
  |-- Decoders
  |-- Rules
  |
  |-- archives.json
  |-- alerts.json
  |
  v
Filebeat
  |
  v
Wazuh Indexer
  |
  v
Wazuh Dashboard
```

The Manager is where event analysis and rule matching happen. The Indexer is where searchable documents are stored.

An event being visible on Windows does not automatically mean that the Wazuh Agent collects it. Likewise, an event being collected does not automatically mean that it generates an alert.

## 2. Event processing flow

I use the following sequence when tracing an event:

1. **Generation:** Windows or Sysmon generates an event.
    
2. **Collection:** The Wazuh Agent collects it according to its configuration.
    
3. **Forwarding:** The Agent sends the event to the Manager.
    
4. **Decoding:** Wazuh identifies the event structure and extracts fields.
    
5. **Analysis:** The Manager evaluates the event against applicable rules.
    
6. **Storage:** The event may be written to the archives, alerts, or both, depending on the configuration and rule match.
    
7. **Indexing:** Filebeat forwards configured log data to the Indexer.
    
8. **Investigation:** I search and inspect the indexed documents through the Dashboard or command line.
    

### Two different questions

|Question|Where I look|
|---|---|
|Did Wazuh receive the event?|`archives.json`|
|Did a detection rule match it?|`alerts.json`|
|Can I search it in the Dashboard?|Wazuh Indexer / Dashboard|

These files answer different questions. I should not use the absence of an alert to conclude that an event was never collected.

## 3. Wazuh Manager configuration

### `ossec.conf`

**Location:**

```
/var/ossec/etc/ossec.conf
```

This is the main Wazuh Manager configuration file. It controls several aspects of the Manager's behavior, including event archiving and alert generation.

Two settings we inspected during Project 01:

```
<logall>no</logall>
<logall_json>yes</logall_json>
<log_alert_level>3</log_alert_level>
```

| Setting           | Meaning                                                                  |
| ----------------- | ------------------------------------------------------------------------ |
| `logall`          | Controls archiving of all received events in the standard archive format |
| `logall_json`     | Controls archiving of all received events in JSON format                 |
| `log_alert_level` | Minimum rule level for an alert to be written to the alert output        |

In our lab, `logall_json` is enabled, so raw events are available in the JSON archive.

**Inspect the settings:**

```
sudo grep -nE 'logall|log_alert_level' /var/ossec/etc/ossec.conf
```

**Important:** These settings are not interchangeable. Archiving an event and generating an alert are separate operations.

## 4. Archives and alerts

These are two of the most useful files when investigating Wazuh event processing.

### 4.1 `archives.json`

**Location:**

```
/var/ossec/logs/archives/archives.json
```

This file contains JSON records for events received by the Manager when JSON archiving is enabled.

It is useful when:

- I want to confirm that an event reached Wazuh.
    
- I want to inspect an event that did not generate an alert.
    
- I need to inspect the original event representation.
    
- I am troubleshooting collection or detection.
    

Example search for a PowerShell Script Block:

```
sudo jq '
  select(
    .data.win.eventdata.scriptBlockText
    | strings
    | contains("Get-ADComputer")
  )
  | {
      timestamp,
      agent: .agent.name,
      event_id: .data.win.system.eventID,
      script: .data.win.eventdata.scriptBlockText
    }
' /var/ossec/logs/archives/archives.json
```

### 4.2 `alerts.json`

**Location:**

```
/var/ossec/logs/alerts/alerts.json
```

This file contains events that matched Wazuh detection rules and met the configured alert threshold.

It adds detection information such as:

- Rule ID
    
- Rule level
    
- Rule description
    
- Rule groups
    
- MITRE ATT&CK mapping, when defined
    
- Agent information
    
- Decoded event fields
    

Example search:

```
sudo jq '
  select(
    .agent.id == "001"
    and (
      (.data.win.eventdata.scriptBlockText // "")
      | contains("Get-ADComputer")
    )
  )
  | {
      timestamp,
      rule_id: .rule.id,
      level: .rule.level,
      event_id: .data.win.system.eventID,
      script: .data.win.eventdata.scriptBlockText
    }
' /var/ossec/logs/alerts/alerts.json
```

### 4.3 Why can `full_log` be absent from an alert?

Some Wazuh rules use:

```
<options>no_full_log</options>
```

This tells Wazuh not to include the full original log in the generated alert. The decoded fields can still be present.

In our investigation, rule `91802` contained this option and was a parent of rule `91805`.

The alerts generated by `91805` contained the decoded PowerShell fields, including `scriptBlockText`, but did not contain `full_log`.

This explains why a search that depends on `.full_log` can return nothing even though the alert exists.

**Correct approach:** search using the decoded fields available in the alert, for example:

```
.data.win.eventdata.scriptBlockText
.data.win.eventdata.scriptBlockId
.data.win.system.eventID
```

Do not assume that every alert contains every field present in the original event.

### 4.4 Archives vs alerts

|Property|`archives.json`|`alerts.json`|
|---|---|---|
|Purpose|Event archive|Detection output|
|Contains non-alert events|Yes, when archived|No|
|Contains rule metadata|Not necessarily|Yes|
|Contains decoded fields|Yes|Yes, when retained|
|Contains `full_log`|Available in our inspected records|May be omitted by rule options|
|Main use|Collection troubleshooting|Detection and investigation|

### 4.5 Event IDs are not the same as archive IDs

A Windows Event ID identifies the type of Windows event, such as `4104`.

A Wazuh record's top-level `id` is a Wazuh-generated identifier. During our investigation, filtering only by that archive `id` returned multiple records. It was therefore not a reliable way to isolate one particular PowerShell Script Block.

For an exact test event, use its ScriptBlock ID:

```
sudo jq '
  select(
    .data.win.eventdata.scriptBlockId
    == "REPLACE_WITH_SCRIPTBLOCK_ID"
  )
' /var/ossec/logs/archives/archives.json
```

The ScriptBlock ID is particularly useful for identifying a specific PowerShell script block across searches.

## 5. Decoders

A decoder is responsible for interpreting an incoming event and extracting useful fields from it.

For example, a Windows Event Channel event can be decoded into fields such as:

```
win.system.providerName
win.system.eventID
win.system.channel
win.system.computer
win.eventdata.scriptBlockText
win.eventdata.scriptBlockId
```

These fields are then available to rules.

### Decoder directories

Built-in decoders are stored under:

```
/var/ossec/ruleset/decoders/
```

Custom decoder files are stored under:

```
/var/ossec/etc/decoders/
```

The built-in decoder directory is part of the Wazuh ruleset installation. It is not the place to store my own custom decoder configuration.

### How to inspect decoders

List the built-in decoder files:

```
sudo ls -lah /var/ossec/ruleset/decoders/
```

Search for Windows-related decoder definitions:

```
sudo grep -RniE 'windows|eventchannel' \
  /var/ossec/ruleset/decoders/
```

List custom decoder files:

```
sudo ls -lah /var/ossec/etc/decoders/
```

### Decoder vs rule

|Decoder|Rule|
|---|---|
|Understands the event structure|Evaluates the event's content|
|Extracts fields|Uses fields to identify behavior|
|Helps make data readable|Determines whether an alert should be generated|

A decoder does not automatically generate an alert. It prepares the event for analysis.

## 6. Rules and the ruleset directory

Rules determine whether an event matches a detection condition.

A rule can check:

- Event ID
    
- Event channel
    
- Provider name
    
- Process or command information
    
- Script content
    
- Source IP
    
- Fields extracted by a decoder
    
- Whether a previous rule matched
    

### Ruleset directory

**Location:**

```
/var/ossec/ruleset/
```

This directory contains Wazuh's built-in detection content.

The two important subdirectories are:

```
/var/ossec/ruleset/
├── decoders/
└── rules/
```

Built-in rules are stored in:

```
/var/ossec/ruleset/rules/
```

During Project 01, we inspected:

```
/var/ossec/ruleset/rules/0915-win-powershell_rules.xml
```

This file contains built-in PowerShell detection rules, including rules `91801`, `91802`, and `91805`.

### Inspect a built-in rule

```
sudo grep -n -A12 -B3 'id="91805"' \
  /var/ossec/ruleset/rules/0915-win-powershell_rules.xml
```

Search for other PowerShell rules:

```
sudo grep -n '<rule id=' \
  /var/ossec/ruleset/rules/0915-win-powershell_rules.xml
```

**Important:** Built-in rules belong to the Wazuh ruleset. I should inspect and understand them before creating a custom rule. I should not edit the installed ruleset files directly for project-specific changes.

## 7. Local rules

### `local_rules.xml`

**Location:**

```
/var/ossec/etc/rules/local_rules.xml
```

This is where I can define local custom rules without modifying the built-in Wazuh ruleset.

It is different from the built-in rules directory:

|Location|Purpose|
|---|---|
|`/var/ossec/ruleset/rules/`|Wazuh-provided rules|
|`/var/ossec/etc/rules/`|Local/custom rule configuration|
|`/var/ossec/etc/rules/local_rules.xml`|Main local rules file used in our work|

Our file currently contains the original SSH example rule `100001`. The experimental PowerShell rule `100100` was removed after confirming that the built-in rule `91805` already detected the test.

### Inspect local rules

```
sudo cat /var/ossec/etc/rules/local_rules.xml
```

Search for a specific rule ID:

```
sudo grep -n -A10 -B3 'id="100001"' \
  /var/ossec/etc/rules/local_rules.xml
```

### Rule IDs

Wazuh rules have IDs. The built-in PowerShell rule we validated is `91805`.

Local rules should use an appropriate local ID range and must not collide with existing rule IDs. Before adding a rule, inspect the existing configuration and the Wazuh documentation for the version in use.

### Validate and reload local rules

After editing a local rule:

```
sudo /var/ossec/bin/wazuh-analysisd -t
```

This checks the analysis configuration for errors.

If validation succeeds, restart the Manager to load the changes:

```
sudo systemctl restart wazuh-manager
```

Check the service:

```
sudo systemctl is-active wazuh-manager
```

A successful syntax test and service restart do not prove that a rule matches the intended event. A controlled test and alert inspection are still required.

## 8. Rule matching and parent-child relationships

Wazuh rules can be linked through parent-child relationships.

A child rule can use `<if_sid>` to require that a previous rule matched.

For example, the PowerShell rules we inspected follow this general chain:

```
60000 / 60010
      |
      v
    91801
      |
      v
    91802
      |
      v
    91805
```

The relevant conditions in our investigation were:

|Rule|Role|
|---|---|
|`60000`|General Windows event classification|
|`60010`|Windows warning-event classification|
|`91801`|PowerShell Operational channel classification|
|`91802`|PowerShell Script Block classification|
|`91805`|Detects the `Get-ADComputer` string in script content|

The actual rule conditions determine which parent path is followed. This diagram is a simplified view of the rules we inspected, not a universal path for every Windows event.

### Why parent rules matter

A rule can contain a correct field condition and still fail to match if its required parent rule did not match.

When troubleshooting:

1. Identify the target rule.
    
2. Inspect its `<if_sid>` conditions.
    
3. Inspect the parent rules.
    
4. Verify the decoder and fields.
    
5. Check the actual alert output.
    

Do not immediately create a new custom rule before understanding the existing rule chain.

## 9. Filebeat and the Indexer

### Filebeat

Filebeat reads configured log files and forwards their contents to the Wazuh Indexer.

In our architecture, it is the forwarding component between the Manager's local log files and the Indexer.

The relevant data sources include:

- Wazuh alerts
    
- Wazuh archives, when configured for forwarding
    

The existence of `archives.json` on the Manager does not, by itself, prove that archive events are indexed. The Filebeat configuration and the Indexer must also be checked.

### Wazuh Indexer

The Indexer stores searchable event documents.

For example, archive documents can appear in indices following a naming pattern such as:

```
wazuh-archives-4.x-YYYY.MM.DD
```

The Dashboard queries these indices to display event data.

### Dashboard vs local JSON files

|Local files|Dashboard|
|---|---|
|Direct access to Manager log output|Searchable indexed documents|
|Useful for troubleshooting the Manager|Useful for routine investigation|
|Uses `jq`, `grep`, and other CLI tools|Uses queries and visualizations|

A local JSON record and an indexed document represent data at different points in the pipeline. If an event exists locally but not in the Dashboard, I should investigate forwarding, indexing, and the selected index/time range before assuming collection failed.

## 10. Wazuh logtest

`wazuh-logtest` is a tool for testing how Wazuh decodes and analyzes a supplied log.

Run it with:

```
sudo /var/ossec/bin/wazuh-logtest
```

It displays processing phases, including:

- Phase 1: pre-decoding
    
- Phase 2: decoding
    
- Phase 3: rule matching
    

It is useful for checking decoder output and testing rule logic.

### A limitation we encountered

We extracted a Windows event's `full_log` from `archives.json` and piped it into `wazuh-logtest`.

The tool decoded the JSON content using the generic JSON decoder and reported `stdin` as the location. It did not recreate the original `windows_eventchannel` decoder context from the live event pipeline.

Therefore, that replay was useful for inspecting decoded JSON fields, but it was not a valid reproduction of the original Windows Event Channel rule chain.

**Lesson:** A logtest result is only meaningful when the test input and decoding context are appropriate for the event being investigated.

## 11. Investigation workflow

When a Windows event is missing or a detection does not behave as expected, I use this order:

1. **Confirm local generation:** check Windows Event Viewer or Sysmon logs.
    
2. **Confirm collection:** search `archives.json`.
    
3. **Inspect the event:** examine its timestamp, provider, channel, event ID, and relevant event data.
    
4. **Check decoding:** identify the decoder and extracted fields.
    
5. **Inspect the rule chain:** check the target rule and its parents.
    
6. **Check alerts:** search `alerts.json` using decoded fields.
    
7. **Check indexing:** confirm the corresponding data is searchable in the Dashboard.
    
8. **Record the result:** distinguish collection, detection, and indexing evidence.
    

This avoids changing detection rules before establishing which stage is actually failing.

## 12. Important paths

|Path|Purpose|
|---|---|
|`/var/ossec/etc/ossec.conf`|Manager configuration|
|`/var/ossec/etc/rules/local_rules.xml`|Local detection rules|
|`/var/ossec/etc/rules/`|Custom/local rule files|
|`/var/ossec/etc/decoders/`|Custom/local decoder files|
|`/var/ossec/ruleset/rules/`|Built-in Wazuh rules|
|`/var/ossec/ruleset/decoders/`|Built-in Wazuh decoders|
|`/var/ossec/logs/archives/archives.json`|JSON event archive|
|`/var/ossec/logs/alerts/alerts.json`|JSON alert output|
|`/var/ossec/bin/wazuh-logtest`|Rule and decoder testing tool|

## 13. Lessons from Project 01

- An event can be collected without generating an alert.
    
- An alert is evidence that a rule matched; it is not proof that the behavior was malicious.
    
- Decoders extract fields; rules evaluate those fields.
    
- Parent rules can affect whether child rules are evaluated.
    
- `no_full_log` can remove the original log from an alert while retaining decoded fields.
    
- `archives.json` and `alerts.json` must be queried according to their different structures.
    
- A successful configuration test does not prove that the intended detection works.
    
- Built-in rules should be inspected before creating custom replacements.
    
- Event IDs, Wazuh record IDs, and ScriptBlock IDs identify different things.
    
- Collection, detection, indexing, and investigation are separate validation stages.
    

---

Related notes:

- [[01 - Project Scope and Architecture]]
    
- [[03 - PowerShell Logging and Wazuh Collection]]
    
- [[04 - Validation Log]]
    
- [[07 - Wazuh Raw Archive Collection and Indexing]]
    
- [[09 - Project 01 Commands]]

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
