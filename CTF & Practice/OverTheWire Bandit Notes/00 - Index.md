---
title: Index
type: reference
domain: offensive
status: maintained
evidence: validated
tags: [cybersecurity/offensive, overthewire-bandit, ssh]
created: 2026-12-06
updated: 2026-12-06
review: 2026-12-07
---

# Index

> The starting point for the OverTheWire Bandit notes: theory, a concept map, a command index, and links to each level.

**Theory**: [what is ssh (Secure Shell)?](00%20-%20Index.md#what-is-ssh-secure-shell-) | [Problem SSH solved](00%20-%20Index.md#problem-ssh-solved) | [The core value of SSH](00%20-%20Index.md#the-core-value-of-ssh) | [SSH notes](00%20-%20Index.md#ssh-notes)

| Level | Topic | Key command(s) | Link |
|---|---|---|---|
| 0 | First SSH login, reading a file | `ssh`, `cat` | [Bandit Level 0](01%20-%20Bandit%20Level%200.md) |
| 1 | File named `-` | `cat ./-` | [Bandit Level 1](02%20-%20Bandit%20Level%201.md) |
| 2 | File name with spaces | quotes, `\`, `--` | [Bandit Level 2](03%20-%20Bandit%20Level%202.md) |
| 3 | Hidden files | `ls -a`, `cat .` + Tab | [Bandit Level 3](04%20-%20Bandit%20Level%203.md) |
| 4 | Find the human-readable file | `file`, `for` loop | [Bandit Level 4](05%20-%20Bandit%20Level%204.md) |
| 5 | Find by size / not executable | `find` | [Bandit Level 5](06%20-%20Bandit%20Level%205.md) |
| 6 | Find by owner / group / size on the whole server | `find`, `2>/dev/null` | [Bandit Level 6](07%20-%20Bandit%20Level%206.md) |

## Concept Map

| Concept | Where |
|---|---|
| SSH connection command (`-p 2220`) | [Bandit Level 0](01%20-%20Bandit%20Level%200.md), [SSH notes](00%20-%20Index.md#ssh-notes) |
| Filenames that look like options (`-`, `--`) | [Bandit Level 1](02%20-%20Bandit%20Level%201.md), [Bandit Level 2](03%20-%20Bandit%20Level%202.md), [Bandit Level 4](05%20-%20Bandit%20Level%204.md) |
| Quoting / escaping spaces, word splitting | [Bandit Level 2](03%20-%20Bandit%20Level%202.md) |
| File naming conventions, batch rename | [Bandit Level 2](03%20-%20Bandit%20Level%202.md) |
| Hidden files | [Bandit Level 3](04%20-%20Bandit%20Level%203.md), [Bandit Level 5](06%20-%20Bandit%20Level%205.md) |
| Tab completion | [Bandit Level 3](04%20-%20Bandit%20Level%203.md) |
| File types, loops in bash | [Bandit Level 4](05%20-%20Bandit%20Level%204.md) |
| `find` (syntax, filters, actions, `-size` units) | [Bandit Level 5](06%20-%20Bandit%20Level%205.md), [Bandit Level 6](07%20-%20Bandit%20Level%206.md) |
| Permissions, owner, group | [Bandit Level 6](07%20-%20Bandit%20Level%206.md) |
| Standard streams, `2>/dev/null` | [Bandit Level 6](07%20-%20Bandit%20Level%206.md) |
| Host fingerprint, port, SSH keys | [SSH notes](00%20-%20Index.md#ssh-notes) |

## Command Index

| Command | Used for | Level |
|---|---|---|
| `ssh user@host -p 2220` | Connect to the server | [Bandit Level 0](01%20-%20Bandit%20Level%200.md) |
| `cat` | Read a file | [Bandit Level 0](01%20-%20Bandit%20Level%200.md) |
| `cat ./-` | Read a file named `-` | [Bandit Level 1](02%20-%20Bandit%20Level%201.md) |
| `cat "./name with spaces"` / `cat name\ with\ spaces` | Files with spaces | [Bandit Level 2](03%20-%20Bandit%20Level%202.md) |
| `cat -- file` | Read a file whose name starts with `-` | [Bandit Level 2](03%20-%20Bandit%20Level%202.md), [Bandit Level 4](05%20-%20Bandit%20Level%204.md) |
| `ls -a` | List hidden files | [Bandit Level 3](04%20-%20Bandit%20Level%203.md) |
| `for file in ./*; do ... done` | Loop over every file | [Bandit Level 4](05%20-%20Bandit%20Level%204.md) |
| `file ./inhere/*` | Detect ASCII text vs data | [Bandit Level 4](05%20-%20Bandit%20Level%204.md) |
| `find . -type f -size 1033c ! -executable` | Find by size, not executable | [Bandit Level 5](06%20-%20Bandit%20Level%205.md) |
| `find / -type f -size 33c -user bandit7 -group bandit6 2>/dev/null` | Find by owner/group/size, hide errors | [Bandit Level 6](07%20-%20Bandit%20Level%206.md) |
| `ls -l`, `id` | Read permissions, owner, group | [Bandit Level 6](07%20-%20Bandit%20Level%206.md) |
| `man find` | Check an option in the manual | [Bandit Level 5](06%20-%20Bandit%20Level%205.md) |

## what is ssh (Secure Shell) ?

**SSH** is a secure cryptographic network protocol used to connect and control a remote computer over an unsecure network (like the internet).

## Problem SSH solved

Before **SSH**, developers used the old system **Telnet**, which was dangerous because it transmitted everything in **plain text**.

**Logging into a server using Telnet at a coffee shop, an attacker on the same WI-FI could read your pass and see your keystrokes effortlessly.**

**SSH** solves this by using **strong mathematical encryption**. So, when an attacker intercepts data mid-flight it looks like absolute **gibberish**.

## The core value of SSH

### Remote Server Administration

Most servers running the cloud like AWS or Google Cloud do not have a monitor, keyboard or graphical user interface attached to them. They sit in massive data centers. Engineers use SSH to log into them remotely to configure software, update websites, or fix errors entirely from their local command line. [OLOID - Everything You Must Know About Security Shell (SSH)](https://www.oloid.com/blog/everything-you-must-know-about-security-shell).

### Encrypted Automation (SSH Keys)

Production setups rely on **SSH Keys** which are **pairs of long, unbreakable cryptographic files**. They allow software scripts and automated servers to log into each other securely without a human ever having to type a password. [SSH Academy - SSH Protocol – Secure Remote Login and File Transfer](https://www.ssh.com/academy/ssh/protocol).

### Secure File Transfer (SFTP / SCP)

**SSH** includes subsystems like **SFTP (SSH File Transfer Protocol)** and **SCP (Secure Copy)**. This means we can securely move large project folders or sensitive logs back and forth between the local computer and the cloud server using the exact same secure channel. [GoAnywhere - What Is SSH and How Does It Work?](https://www.goanywhere.com/blog/what-is-ssh-and-how-does-it-work).

## SSH notes

**Host fingerprint**: the first time we connect, SSH shows the fingerprint of the server's key and asks if we want to continue (yes/no), then it saves the key in `~/.ssh/known_hosts`. If the key changes later, SSH shows a warning (the server was reinstalled or someone is intercepting the connection).

**Port**: the default port of SSH is 22, Bandit uses port 2220 so we must write `-p 2220`.

**SSH Keys**: `ssh-keygen` creates a pair: a **private key** (stays on our machine, never share it) and a **public key** (added to `~/.ssh/authorized_keys` on the server). We connect with `ssh -i private_key user@host -p port` and the private key file must be protected (`chmod 600`) or SSH refuses it. Later Bandit levels use a private key instead of a password.

[Next](01%20-%20Bandit%20Level%200.md)

## Review questions

> [!question]- What does SSH use to prevent an attacker on the same Wi-Fi from reading your password?
> <details><summary>Answer</summary>Strong mathematical encryption — intercepted data looks like gibberish.</details>

> [!question]- Which port does Bandit use for SSH, and what flag sets it?
> <details><summary>Answer</summary>Port 2220, set with `-p 2220`.</details>

> [!question]- What does `2>/dev/null` hide?
> <details><summary>Answer</summary>Standard error (stderr) — permission-denied errors from `find`, for example.</details>

## Related

- [Bandit Level 0](01%20-%20Bandit%20Level%200.md)
- [Command reference](../Commands/01%20-%20Linux%20Commands.md)