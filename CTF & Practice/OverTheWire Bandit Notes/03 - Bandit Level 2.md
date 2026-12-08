---
title: Bandit Level 2
type: lab
domain: offensive
status: maintained
evidence: validated
tags: [cybersecurity/offensive, overthewire-bandit, file-handling, quoting, escaping]
created: 2026-12-06
updated: 2026-12-06
review: 2026-12-07
---

# Bandit Level 2

> Reading a file with spaces and dashes in the name using quotes, escaping, or `--`.

```bash
ssh bandit2@bandit.labs.overthewire.org -p 2220
```

**Password**: [REDACTED — retrieve from the live challenge]

**Context**: The password for the next level is stored in a file called `--spaces in this filename--` located in the home directory.

**Problem encountered**:

**First problem**:
```bash
cat --spaces in this filename--
error: unexpected argument '--spaces' found

  tip: to pass '--spaces' as a value, use '-- --spaces'

Usage: cat [OPTION]... [FILE]...
For more information, try '--help'.
```
`cat` treated `--spaces` as an option. However, it is not an existing argument for the command `cat`.

**Second problem**:
```bash
cat ./--spaces in this filename--
cat: ./--spaces: No such file or directory
cat: in: No such file or directory
cat: this: No such file or directory
cat: filename--: No such file or directory
```
The shell split the file name at the spaces before running `cat` (word splitting), so `cat` treated the parts as separate filenames: `--spaces`, `in`, `this` and `filename--`. Those files do not exist; the actual filename is `--spaces in this filename--`.

**Solutions**:

**First Solution**: Use Quotation Marks `""` with `./` (quotes fix the spaces, `./` fixes the dashes):
```bash
cat "./--spaces in this filename--"
```

**Second Solution**: Escape the Spaces: Place a backslash (`\`) directly before every space character.
```bash
cat ./--spaces\ in\ this\ filename--
```

**Third Solution**: Use `--` (end of options) with quotes:
```bash
cat -- "--spaces in this filename--"
```

**Output**: [REDACTED in the public copy — retrieve it from the live Bandit challenge during practice]

**Notes**: **Best Practice for Naming Files**:
- **Snake Case**: Replace spaces with underscores → `my_file_name.txt`
- **Kebab Case**: Replace spaces with hyphens/dashes → `my-file-name.txt`
- **Camel Case**: Capitalize the first letter of each word without spaces → `MyFileName.txt`

**Batch Renaming Files**:
```bash
for file in *\ *; do mv "$file" "${file// /_}"; done
```

**See also**: [Bandit Level 1](02%20-%20Bandit%20Level%201.md) (the `./` trick), [Bandit Level 4](05%20-%20Bandit%20Level%204.md) (more about `--`)

[Index](00%20-%20Index.md) | [Previous](02%20-%20Bandit%20Level%201.md) | [Next](04%20-%20Bandit%20Level%203.md)

## Review questions

> [!question]- Why does `cat ./--spaces in this filename--` fail?
> <details><summary>Answer</summary>The shell performs word splitting on the unquoted filename, treating each space-separated part as a separate argument to `cat`.</details>

> [!question]- What does `--` do in `cat -- "--spaces in this filename--"`?
> <details><summary>Answer</summary>It signals "end of options" — everything after `--` is treated as a filename, even if it starts with `-`.</details>

> [!question]- Which naming convention replaces spaces with underscores?
> <details><summary>Answer</summary>Snake Case (e.g., `my_file_name.txt`).</details>

## Related

- [Index](00%20-%20Index.md)
- [Bandit Level 1](02%20-%20Bandit%20Level%201.md)
- [Bandit Level 3](04%20-%20Bandit%20Level%203.md)
- [Command reference](../Commands/01%20-%20Linux%20Commands.md)