---
title: Bandit Level 0
type: lab
domain: offensive
status: maintained
evidence: validated
tags: [cybersecurity/offensive, overthewire-bandit, ssh]
created: 2026-12-06
updated: 2026-12-06
review: 2026-12-07
---

# Bandit Level 0

> My first SSH login into the Bandit game and reading the `readme` file.

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

**Password**: [REDACTED — retrieve from the live challenge]

**Command**: `cat readme`

**Output**: Congratulations on your first steps into the bandit game!! Please make sure you have read the rules at https://overthewire.org/rules/ If you are following a course, workshop, walkthrough or other educational activity, please inform the instructor about the rules as well and encourage them to contribute to the OverTheWire community so we can keep these games free!

The password you are looking for is: `[REDACTED in the public copy — retrieve it from the live Bandit challenge during practice]`

**See also**: [what is ssh (Secure Shell)?](00%20-%20Index.md#what-is-ssh-secure-shell-), [SSH notes](00%20-%20Index.md#ssh-notes)

[Index](00%20-%20Index.md) | [Next](02%20-%20Bandit%20Level%201.md)

## Review questions

> [!question]- What command connects to Bandit?
> <details><summary>Answer</summary>`ssh bandit0@bandit.labs.overthewire.org -p 2220`.</details>

> [!question]- What file holds the first password?
> <details><summary>Answer</summary>`readme`, read with `cat readme`.</details>

## Related

- [Index](00%20-%20Index.md)
- [Bandit Level 1](02%20-%20Bandit%20Level%201.md)