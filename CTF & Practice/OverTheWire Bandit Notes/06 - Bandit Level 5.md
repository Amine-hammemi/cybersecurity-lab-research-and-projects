---
title: Bandit Level 5
type: lab
domain: offensive
status: maintained
evidence: validated
tags: [cybersecurity/offensive, overthewire-bandit, find, file-filters]
created: 2026-12-06
updated: 2026-12-06
review: 2026-12-07
---

# Bandit Level 5

> Using `find` to locate a file by size, type, and executable bit under the `inhere` directory.

```bash
ssh bandit5@bandit.labs.overthewire.org -p 2220
```

**Password**: [REDACTED — retrieve from the live challenge]

**Context**: The password for the next level is stored in a file somewhere under the **inhere** directory and has all of the following properties:
- human-readable
- 1033 bytes in size
- not executable

**Solution**: Use the `find` command to see which file meets the requirements to get the next password.
```bash
find . -type f -size 1033c ! -executable
```

**Output**: `./maybehere07/.file2`

```bash
cat ./maybehere07/.file2
```

**Output**: [REDACTED in the public copy — retrieve it from the live Bandit challenge during practice]

**Notes**: **The absolute general syntax for the find command in Unix/Linux is**:
```bash
find [starting_directories] [expression_options] [filters/tests] [actions]
```

1. **`[starting_directories]`** → where to look
   - `.` : Search current directory and **subdirectories**.
   - `/` : Search the entire system.
   - `/var/log` `/tmp` : search multiple specific directories.

2. **`[expression_options]`** → how to behave
   - `-maxdepth N` : Descend at most N levels of directories.
   - `-mindepth N` : Do not apply tests at levels less than N.
   - `-L` : Follow symbolic links.

3. **`[filters/tests]`** (What to look for)
   - **By Name:** `-name "pattern"` (case-sensitive) or `-iname "pattern"` (case-insensitive).
   - **By Type:** `-type f` (files), `-type d` (directories), `-type l` (symlinks).
   - **By Size:** `-size +10M` (greater than 10MB), `-size -5k` (less than 5KB), `-size 1033c` (exactly 1033 bytes).
   - **By Time:** `-mtime -7` (modified in last 7 days), `-amin +60` (accessed more than 60 minutes ago).
   - **By Ownership/Permissions:** `-user username`, `-group groupname`, `-perm 644`.

4. **`[actions]`** (What to do with the results) If omitted, it defaults to `-print` (displaying paths on the screen).
   - `-print` : Plain text output (default).
   - `-delete` : Delete matched files instantly (use with extreme caution).
   - `-exec command {} +` : Run an external command efficiently over all found files at once.
   - `-exec command {} \;` : Run an external command separately for _each_ found file.

**Example**:
```bash
find /path/to/search -maxdepth 2 -type f -name "*.log" -size +1M -exec chmod 644 {} +
```

**About `-size`**: Without a suffix, `find` counts blocks of 512 bytes, so always add a unit: `c` bytes, `k` kibibytes, `M` mebibytes, `G` gibibytes. `+n` greater than, `-n` less than, `n` exactly.

**Check the manual**: `man find` (search with `/text`, quit with `q`) or `find --help`.

**See also**: [Bandit Level 3](04%20-%20Bandit%20Level%203.md) (hidden file), [Bandit Level 6](07%20-%20Bandit%20Level%206.md) (`find` again)

[Index](00%20-%20Index.md) | [Previous](05%20-%20Bandit%20Level%204.md) | [Next](07%20-%20Bandit%20Level%206.md)

## Review questions

> [!question]- What does `-size 1033c` mean in `find`?
> <details><summary>Answer</summary>Exactly 1033 bytes (the `c` suffix means bytes).</details>

> [!question]- What does `! -executable` do?
> <details><summary>Answer</summary>Negates the test — matches files that are NOT executable by the current user.</details>

> [!question]- What is the default action of `find` if none is specified?
> <details><summary>Answer</summary>`-print` — display the matching file paths on screen.</details>

## Related

- [Index](00%20-%20Index.md)
- [Bandit Level 4](05%20-%20Bandit%20Level%204.md)
- [Bandit Level 6](07%20-%20Bandit%20Level%206.md)
- [Command reference](../Commands/01%20-%20Linux%20Commands.md)