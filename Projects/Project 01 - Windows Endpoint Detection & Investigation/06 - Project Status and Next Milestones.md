---
title: Project Status and Next Milestones
type: project-status
status: in-progress
---

# Project Status and Next Milestones

## Contents

- [[#Current status|Current status]]
- [[#Progress by phase|Progress by phase]]
- [[#Next milestones|Next milestones]]
- [[#Completion criteria|Completion criteria]]
- [[#Related project notes|Related project notes]]
    

---

## Current status

**Project 01 is in progress.** The telemetry foundation is validated, and initial built-in PowerShell detection has been confirmed. Custom detection engineering, correlation and incident investigation remain.

### Current phase

**Detection Engineering**

The next objective is to define a controlled behaviour, identify its expected telemetry, and develop and validate a focused detection.

## Progress by phase

|Phase|Status|Evidence / reference|
|---|---|---|
|Lab architecture|Configured|[[01 - Project Scope and Architecture\|Scope and Architecture]]|
|Windows endpoint and Wazuh Agent|Validated|[[04 - Validation Log\|Validation Log]]|
|Sysmon and PowerShell collection|Validated|[[04 - Validation Log\|Validation Log]]|
|Raw archive collection and indexing|Validated|[[07 - Wazuh Raw Archive Collection and Indexing\|Archive Collection and Indexing]]|
|Controlled Sysmon Event ID 11|End-to-end validated|[[04 - Validation Log\|Validation Log]]|
|Controlled PowerShell Event ID 4104|End-to-end validated|[[04 - Validation Log\|Validation Log]]|
|Built-in PowerShell rule 91805|Matching alerts validated|[[04 - Validation Log\|Validation Log]]|
|Custom detection rules|Pending|—|
|Controlled suspicious-activity scenario|Pending|—|
|Cross-source correlation|Pending|—|
|Incident investigation and report|Pending|—|

## Next milestones

### 1. Complete Windows fundamentals

Complete the five-module foundation track in [[05 - Investigation Methodology and Learning Plan|05 - Investigation Methodology and Learning Plan]].

Focus on understanding the Windows process, PowerShell and event evidence needed for the investigation—not just completing the exercises.

### 2. Define a controlled scenario

Design a repeatable, benign scenario that produces relevant telemetry, such as:

- PowerShell process creation.
    
- Script Block Logging.
    
- Harmless file creation.
    
- A child process launch, if needed.
    

Consider scheduled-task activity only after reviewing how Task Scheduler works and how to validate its events.

Use lab-written scripts and clear test markers. Do not download or execute untrusted scripts.

### 3. Develop and validate detection logic

- Identify the expected telemetry for each scenario step.
    
- Review existing Wazuh rules before creating custom rules.
    
- Build a narrowly scoped custom rule.
    
- Test expected matches and benign lookalikes.
    
- Tune false positives and document limitations.
    

### 4. Investigate and report

- Reconstruct the process and script timeline.
    
- Identify relevant users, parent processes, command lines and file paths.
    
- Include persistence evidence only if the scenario actually tests it.
    
- Separate observed facts from hypotheses.
    
- Produce an evidence-based incident report with a supported classification.
    

### 5. Prepare the portfolio version

- Add sanitized architecture and telemetry diagrams.
    
- Include selected screenshots and sample fields with sensitive information redacted.
    
- Document setup, scenario, detection logic, results and limitations.
    
- Claim only what the evidence demonstrates.
    

## Completion criteria

Project 01 can be considered complete when it contains:

- A documented, controlled scenario.
    
- A validated custom detection rule.
    
- Evidence of expected matches and benign lookalike testing.
    
- A correlated event timeline.
    
- An evidence-based investigation report.
    
- Clear documentation of limitations and lessons learned.
    

## Related project notes

| Note                                                                                                                  | Use                                                   |
| --------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------- |
| [[README\|README]]                                                                                                   | Project entry point and documentation index           |
| [[01 - Project Scope and Architecture\|01 - Project Scope and Architecture]]                               | Project goal, architecture and scope                  |
| [[04 - Validation Log\|04 - Validation Log]]                                                                   | Detailed test evidence and results                    |
| [[05 - Investigation Methodology and Learning Plan\|05 - Investigation Methodology and Learning Plan]]   | Windows fundamentals and investigation learning track |
| [[07 - Wazuh Raw Archive Collection and Indexing\|07 - Wazuh Raw Archive Collection and Indexing]]     | Archive and indexing pipeline                         |
| [[08 - Wazuh Components and Configuration Reference\|08 - Wazuh Components and Configuration Reference]] | Wazuh component and configuration reference           |
| [[09 - Commands\|09 - Project 01 Commands]]                                                       | Project-specific operational commands                 |

## Project navigation

| Note                                                                                                   | Use                                           |
| ------------------------------------------------------------------------------------------------------ | --------------------------------------------- |
| [[README\|README]]                                                                                     | Project overview and documentation index      |
| [[01 - Project Scope and Architecture\|01 - Scope and Architecture]]                                   | Goal, lab architecture and scope              |
| [[02 - Windows Telemetry Sources\|02 - Windows Telemetry Sources]]                                     | Event sources and field meaning               |
| [[03 - PowerShell Logging and Wazuh Collection\|03 - PowerShell Logging and Wazuh Collection]]         | PowerShell policy and Agent collection        |
| [[04 - Validation Log\|04 - Validation Log]]                                                           | Test evidence and results                     |
| [[05 - Investigation Methodology and Learning Plan\|05 - Investigation Methodology and Learning Plan]] | Learning track and investigation workflow     |
| [[06 - Project Status and Next Milestones\|06 - Project Status and Next Milestones]]                   | Current phase and next actions                |
| [[07 - Wazuh Raw Archive Collection and Indexing\|07 - Raw Archive Collection and Indexing]]           | Archive pipeline investigation                |
| [[08 - Wazuh Components and Configuration Reference\|08 - Wazuh Components Reference]]                 | Wazuh architecture, files, decoders and rules |
| [[09 - Commands\|09 - Commands]]                                                                       | Project operational commands                  |
