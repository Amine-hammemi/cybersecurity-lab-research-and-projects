---
title: Bandit Level 1
type: lab
domain: offensive
status: maintained
evidence: validated
tags: [cybersecurity/offensive, overthewire-bandit, ssh, file-handling]
created: 2026-12-06
updated: 2026-12-06
review: 2026-12-07
---

# Bandit Level 1

> Reading a file named `-` (dash) using `cat ./-` to avoid the stdin interpretation.

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

**Password**: [REDACTED — retrieve from the live challenge]

**Context**: The password for the next level is stored in a file called `-` located in the `~` directory.

**Problem encountered**: When I execute the command `cat -` it doesn't show the file, it waits for input and seems stuck (Ctrl+C to exit).

**Cause of the problem**: The single dash `-` is treated as a command flag or standard I/O option (in `cat`, `-` means read from standard input).

**Solution**: Read the file safely using a relative path like `./` or the absolute path, so the terminal knows that `-` is a file and not an option flag.

```bash
cat ./-
```

**Output**: [REDACTED in the public copy — retrieve it from the live Bandit challenge during practice]

**See also**: [Bandit Level 2](03%20-%20Bandit%20Level%202.md)

[Index](00%20-%20Index.md) | [Previous](01%20-%20Bandit%20Level%200.md) | [Next](03%20-%20Bandit%20Level%202.md)

## Review questions

> [!question]- Why does `cat -` hang instead of reading the file?
> <details><summary>Answer</summary>The dash `-` is interpreted by `cat` as "read from stdin", not as a filename.</details>

> [!question]- What are two ways to read a file named `-`?
> <details><summary>Answer</summary>`cat ./-` or `cat /home/bandit1/-` (absolute path).</details>

## Related

- [Index](00%20-%20Index.md)
- [Bandit Level 0](01%20-%20Bandit%20Level%200.md)
- [Bandit Level 2](03%20-%20Bandit%20Level%202.md)
- [Command reference](../Commands/01%20-%20Linux%20Commands.md)