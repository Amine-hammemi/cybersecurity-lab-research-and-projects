---
title: Project 01 Commands
type: command-reference
status: maintained
---

# Commands

Commands used to configure, inspect, validate, and investigate the Wazuh Home SOC lab.

## Contents

- [[#1. Manager service|1. Manager service]]
- [[#2. Configuration inspection|2. Configuration inspection]]
- [[#3. Rule inspection|3. Rule inspection]]
- [[#4. Configuration validation|4. Configuration validation]]
- [[#5. Archive investigation|5. Archive investigation]]
- [[#6. Alert investigation|6. Alert investigation]]
- [[#7. Extract and correlate events|7. Extract and correlate events]]
- [[#8. Log testing|8. Log testing]]
- [[#9. Troubleshooting logs|9. Troubleshooting logs]]
- [[#10. Git workflow|10. Git workflow]]
- [[#11. Command safety notes|11. Command safety notes]]

---

## 1. Manager service

Commands for checking and managing the Wazuh Manager service.

### Check service status

```
sudo systemctl status wazuh-manager
```

Shows whether the service is running, its main process, and recent service messages.

### Check only whether it is active

```
sudo systemctl is-active wazuh-manager
```

Expected output when running:

```
active
```

Useful for a quick check after restarting the Manager.

### Restart the Manager

```
sudo systemctl restart wazuh-manager
```

Restarts the Manager and reloads its configuration and rules.

Use this after making configuration changes that require a restart.

### Check whether the service starts successfully

```
sudo systemctl status wazuh-manager --no-pager
```

`--no-pager` prints the output directly instead of opening an interactive pager.

---

## 2. Configuration inspection

### Display the main Manager configuration

```
sudo cat /var/ossec/etc/ossec.conf
```

Displays the complete configuration file.

### Find archiving and alert-level settings

```
sudo grep -nE 'logall|log_alert_level' \
  /var/ossec/etc/ossec.conf
```

- `grep` searches for matching lines.
    
- `-n` displays line numbers.
    
- `-E` enables extended regular expressions.
    
- `logall` and `log_alert_level` are the configuration terms being searched.
    

### Display local rules

```
sudo cat /var/ossec/etc/rules/local_rules.xml
```

Useful before and after editing local rules.

### List built-in decoder files

```
sudo ls -lah /var/ossec/ruleset/decoders/
```

### List local decoder files

```
sudo ls -lah /var/ossec/etc/decoders/
```

### List built-in rule files

```
sudo ls -lah /var/ossec/ruleset/rules/
```

---

## 3. Rule inspection

### Inspect the PowerShell rule file

```
sudo less /var/ossec/ruleset/rules/0915-win-powershell_rules.xml
```

Opens the built-in PowerShell rules file in a pager.

Press `q` to exit.

### Find a specific rule and its surrounding lines

```
sudo grep -n -A12 -B3 'id="91805"' \
  /var/ossec/ruleset/rules/0915-win-powershell_rules.xml
```

Options:

|Option|Meaning|
|---|---|
|`-n`|Show line numbers|
|`-A12`|Show 12 lines after the match|
|`-B3`|Show 3 lines before the match|

### List rule IDs in the PowerShell file

```
sudo grep -n '<rule id=' \
  /var/ossec/ruleset/rules/0915-win-powershell_rules.xml
```

Useful for discovering related rules before changing anything.

### Search built-in decoders for Windows-related definitions

```
sudo grep -RniE 'windows|eventchannel' \
  /var/ossec/ruleset/decoders/
```

- `-R` searches recursively.
    
- `-n` prints line numbers.
    
- `-i` ignores case.
    

---

## 4. Configuration validation

### Test the Wazuh analysis configuration

```
sudo /var/ossec/bin/wazuh-analysisd -t
```

Checks the analysis configuration, including rule configuration syntax.

A successful test means the configuration passed this validation. It does not prove that a particular rule will match a particular event.

### Restart after a successful configuration test

```
sudo systemctl restart wazuh-manager
```

### Verify that the Manager is active

```
sudo systemctl is-active wazuh-manager
```

Recommended sequence after editing a local rule:

1. Save the file.
    
2. Run `wazuh-analysisd -t`.
    
3. If validation succeeds, restart the Manager.
    
4. Check that the service is active.
    
5. Generate a controlled test event.
    
6. Inspect `alerts.json` to verify the detection.
    

---

## 5. Archive investigation

Archive file:

```
/var/ossec/logs/archives/archives.json
```

### Search for a specific string in PowerShell Script Block content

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

This searches decoded event fields instead of the complete raw log.

### Filter by agent ID and script content

```
sudo jq '
  select(
    .agent.id == "001"
    and (
      (.data.win.eventdata.scriptBlockText // "")
      | contains("Get-ADComputer")
    )
  )
' /var/ossec/logs/archives/archives.json
```

The `// ""` expression provides an empty string if the field is missing or null. This avoids errors when some events do not contain that field.

### Display only useful event fields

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
      event_id: .data.win.system.eventID,
      channel: .data.win.system.channel,
      scriptBlockText: .data.win.eventdata.scriptBlockText
    }
' /var/ossec/logs/archives/archives.json
```

This is useful when the full JSON record is too large to read.

### Search using a unique ScriptBlock ID

```
sudo jq '
  select(
    .data.win.eventdata.scriptBlockId
    == "REPLACE_WITH_SCRIPTBLOCK_ID"
  )
  | .full_log
' /var/ossec/logs/archives/archives.json
```

A ScriptBlock ID identifies a specific PowerShell script block. It is more useful for isolating an individual test than relying only on the Wazuh record ID.

### Search by timestamp

```
sudo jq '
  select(
    .timestamp == "2026-11-28T19:24:06.114+0000"
  )
' /var/ossec/logs/archives/archives.json
```

Replace the timestamp with the exact value from the event.

---

## 6. Alert investigation

Alert file:

```
/var/ossec/logs/alerts/alerts.json
```

### Search alerts by agent and script content

```
sudo jq '
  select(
    .agent.id == "001"
    and (
      (.data.win.eventdata.scriptBlockText // "")
      | contains("Get-ADComputer")
    )
  )
' /var/ossec/logs/alerts/alerts.json
```

This is the query that confirmed our four PowerShell test alerts.

### Display a compact alert summary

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
      event_id: .data.win.system.eventID,
      channel: .data.win.system.channel,
      scriptBlockText: .data.win.eventdata.scriptBlockText,
      ruleId: .rule.id
    }
' /var/ossec/logs/alerts/alerts.json
```

### Search by rule ID

```
sudo jq '
  select(.rule.id == "91805")
  | {
      timestamp,
      agent: .agent.name,
      rule: .rule.id,
      level: .rule.level,
      description: .rule.description
    }
' /var/ossec/logs/alerts/alerts.json
```

Useful when checking whether a particular detection rule has generated alerts.

### Display MITRE information

```
sudo jq '
  select(.rule.id == "91805")
  | {
      rule_id: .rule.id,
      description: .rule.description,
      mitre: .rule.mitre
    }
' /var/ossec/logs/alerts/alerts.json
```

For our validated rule, the mapping was T1018 — Remote System Discovery.

### Search for an alert using a ScriptBlock ID

```
sudo jq '
  select(
    .data.win.eventdata.scriptBlockId
    == "REPLACE_WITH_SCRIPTBLOCK_ID"
  )
' /var/ossec/logs/alerts/alerts.json
```

Useful when correlating one specific event between archives and alerts.

---

## 7. Extract and correlate events

### Extract the original event using its ScriptBlock ID

```
sudo jq -r '
  select(
    .data.win.eventdata.scriptBlockId
    == "REPLACE_WITH_SCRIPTBLOCK_ID"
  )
  | .full_log
' /var/ossec/logs/archives/archives.json
```

`-r` prints the string without JSON quotation marks and escaping.

### Compare archive and alert records

Use the same ScriptBlock ID in both files:

```
sudo jq '
  select(
    .data.win.eventdata.scriptBlockId
    == "REPLACE_WITH_SCRIPTBLOCK_ID"
  )
  | {
      timestamp,
      script: .data.win.eventdata.scriptBlockText
    }
' /var/ossec/logs/archives/archives.json
```

Then:

```
sudo jq '
  select(
    .data.win.eventdata.scriptBlockId
    == "REPLACE_WITH_SCRIPTBLOCK_ID"
  )
  | {
      timestamp,
      script: .data.win.eventdata.scriptBlockText,
      rule: .rule.id
    }
' /var/ossec/logs/alerts/alerts.json
```

This allows me to establish whether a collected event also generated an alert.

### Important: Wazuh record ID vs ScriptBlock ID

Do not assume that the top-level Wazuh `id` uniquely identifies one raw event in every archive query. In our investigation, filtering by one Wazuh ID returned multiple records.

For the PowerShell tests, the ScriptBlock ID was the reliable correlation field.

---

## 8. Log testing

### Start Wazuh logtest interactively

```
sudo /var/ossec/bin/wazuh-logtest
```

Use it to submit a log and inspect its decoding and rule-matching phases.

### Display available options

```
sudo /var/ossec/bin/wazuh-logtest -h
```

Useful options:

|Option|Purpose|
|---|---|
|`-d`|Debug mode|
|`-l`|Set a custom location|
|`-v`|Verbose output|
|`-q`|Quiet mode|

### Important limitation from our investigation

We piped an archived Windows event's `full_log` into `wazuh-logtest`.

The replay was decoded as generic JSON with `stdin` as its location. It did not reproduce the original `windows_eventchannel` decoder context.

Therefore, the absence of the expected Windows rule match in that replay was not evidence that the live Manager had failed to detect the event.

Use logtest to test rule logic, but make sure the input format and decoder context are appropriate.

---

## 9. Troubleshooting logs

### Display recent Manager service logs

```
sudo journalctl -u wazuh-manager -n 80 --no-pager
```

Shows the last 80 service log entries.

Useful for checking whether the Manager started or stopped and whether systemd reported service failures.

### Display recent Wazuh application logs

```
sudo tail -n 100 /var/ossec/logs/ossec.log
```

Displays the last 100 lines of the Wazuh application log.

### Search for errors and warnings

```
sudo grep -niE 'error|warning|critical' \
  /var/ossec/logs/ossec.log
```

### Search for a specific local rule ID

```
sudo grep -n '100100' /var/ossec/logs/ossec.log
```

The absence of a matching line does not prove that the rule was not loaded. Use configuration validation and actual detection testing as evidence.

---

## 10. Git workflow

Run Git commands from the repository root.

### Check the current directory

```
pwd
```

### Check the repository state

```
git status
```

### Inspect changes

```
git diff
```

### Check for whitespace errors

```
git diff --check
```

### Stage the Project 01 documentation

```
git add "Projects/Project 01 - Windows Endpoint Detection & Investigation/"
```

### Review staged changes

```
git diff --cached
```

### Commit documentation changes

```
git commit -m "docs(project-01): add Wazuh technical references"
```

### Push to GitHub

```
git push origin main
```

Before committing, verify that only the intended project files are staged.

---

## 11. Command safety notes

- Commands using `sudo` run with administrative privileges. Read the command before executing it.
    
- `cat`, `grep`, `jq`, `less`, `tail`, and `ls` are used here for inspection.
    
- `systemctl restart` changes service state and should be used only when a restart is required.
    
- Editing files under `/var/ossec/etc/` changes the active Wazuh configuration.
    
- Do not edit built-in files under `/var/ossec/ruleset/` for ordinary project customization.
    
- Run `wazuh-analysisd -t` before restarting after rule changes.
    
- A successful restart is not the same as a successful detection.
    
- Always retain the exact test timestamp and ScriptBlock ID when collecting investigation evidence.
    

---

Related notes:

- [[01 - Project Scope and Architecture]]
    
- [[04 - Validation Log]]
    
- [[07 - Wazuh Raw Archive Collection and Indexing]]
    
- [[08 - Wazuh Components and Configuration Reference]]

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
