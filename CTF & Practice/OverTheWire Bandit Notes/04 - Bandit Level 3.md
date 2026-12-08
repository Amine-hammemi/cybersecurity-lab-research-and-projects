---
title: Bandit Level 3
type: lab
domain: offensive
status: maintained
evidence: validated
tags: [cybersecurity/offensive, overthewire-bandit, hidden-files, tab-completion]
created: 2026-12-06
updated: 2026-12-06
review: 2026-12-07
---

# Bandit Level 3

> Finding and reading a hidden file in the `inhere` directory using `ls -a` and tab completion.

```bash
ssh bandit3@bandit.labs.overthewire.org -p 2220
```

**Password**: [REDACTED — retrieve from the live challenge]

**Context**: The password for the next level is stored in a hidden file in the **inhere** directory.

**Problem Encountered**: No problem.

**Command used**:
```bash
cat .Hiding-From-You
```
I just typed `cat .` and then pressed Tab, and all the hidden files appeared so I chose the one I wanted to show its content.

**Output**: [REDACTED in the public copy — retrieve it from the live Bandit challenge during practice]

**Notes**: A hidden file is just a file whose name starts with a dot. `ls -a` (or `ls -la`) lists them.

**See also**: [Bandit Level 5](06%20-%20Bandit%20Level%205.md) (`.file2` is a hidden file too)

[Index](00%20-%20Index.md) | [Previous](03%20-%20Bandit%20Level%202.md) | [Next](05%20-%20Bandit%20Level%204.md)

## Review questions

> [!question]- How do you list hidden files in a directory?
> <details><summary>Answer</summary>`ls -a` or `ls -la`.</details>

> [!question]- What character does a hidden file's name start with?
> <details><summary>Answer</summary>A dot (`.`).</details>

> [!question]- How can tab completion help find hidden files?
> <details><summary>Answer</summary>Type `cat .` then press Tab — the shell will complete or list hidden files starting with `.`.</details>

## Related

- [Index](00%20-%20Index.md)
- [Bandit Level 2](03%20-%20Bandit%20Level%202.md)
- [Bandit Level 4](05%20-%20Bandit%20Level%204.md)
- [Command reference](../Commands/01%20-%20Linux%20Commands.md)