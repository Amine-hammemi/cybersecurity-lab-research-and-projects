---
title: Bandit Level 4
type: lab
domain: offensive
status: maintained
evidence: validated
tags: [cybersecurity/offensive, overthewire-bandit, file-types, loops, file-command]
created: 2026-12-06
updated: 2026-12-06
review: 2026-12-07
---

# Bandit Level 4

> Finding the only human-readable file in the `inhere` directory using `file` command and bash loops.

```bash
ssh bandit4@bandit.labs.overthewire.org -p 2220
```

**Password**: [REDACTED — retrieve from the live challenge]

**Context**: The password for the next level is stored in the only human-readable file in the **inhere** directory. Tip: if your terminal is messed up, try the "reset" command.

**No problem Encountered**

**Solutions**:

**First solution**: `cat` every single file under `inhere` directory manually.

**Second solution**: Automate it to save time and effort:
```bash
for file in ./*; do
    if [ -f "$file" ]; then
        cat -- "$file"
        echo ""
    fi
done
```

**Output**:
```
�F1d�aIڗ�3n̊�����7��@Ԭ��ci^�
���Nm����t���~
��L]y���wæ����b
Yi�u`p�L),�=���7�=動_g3}��^܎O3
a0q�܃��b��H~
            R>����ˡ��b�
����r�ul���|v,�c`�E�JC��H)
�.�6���f���f�ku�	cc4ȅ2��wk�pt�
�?/�[��?
        x��
           �S7Y]��1ܿV���7
[REDACTED Bandit challenge password]
}a�"����d]���:�v�&��}b�m6:�79
�D�w��W%��"S��nAy.�KƩ���"6�
```
The only string which is human-readable is: [REDACTED Bandit challenge password] which is located in the file `-file07`.

**Third Solution (best)**: Use the `file` command to show if a file is **ASCII text** (human-readable) or **data**.
```bash
file ./inhere/*
```

**Output**:
```
./-file00: data
./-file01: data
./-file02: data
./-file03: data
./-file04: data
./-file05: data
./-file06: data
./-file07: ASCII text
./-file08: data
./-file09: data
```
So we can notice that the file `-file07` is **ASCII text** so it is the readable data.
```bash
cat ./inhere/-file07
```

**Output**:
```
[REDACTED Bandit challenge password]
```

**Notes**: **The `--` option**: It means "end of options" — everything after it is a filename even if it starts with `-`. That is why `cat -- "$file"` works with files like `-file07` (same idea as `./` in level 1 and level 2). We also quote `"$file"` so the shell does not split names with spaces.

**See also**: [Bandit Level 1](02%20-%20Bandit%20Level%201.md), [Bandit Level 2](03%20-%20Bandit%20Level%202.md), [Bandit Level 5](06%20-%20Bandit%20Level%205.md) (`find` is another way to filter files)

[Index](00%20-%20Index.md) | [Previous](04%20-%20Bandit%20Level%203.md) | [Next](06%20-%20Bandit%20Level%205.md)

## Review questions

> [!question]- What does the `file` command do?
> <details><summary>Answer</summary>It detects the type of a file (e.g., ASCII text, data, executable) by examining its contents, not just its extension.</details>

> [!question]- Why use `cat -- "$file"` instead of `cat $file`?
> <details><summary>Answer</summary>`--` prevents files starting with `-` from being interpreted as options; quoting prevents word splitting on spaces.</details>

> [!question]- How do you loop over all files in a directory in bash?
> <details><summary>Answer</summary>`for file in ./*; do ... done`</details>

## Related

- [Index](00%20-%20Index.md)
- [Bandit Level 3](04%20-%20Bandit%20Level%203.md)
- [Bandit Level 5](06%20-%20Bandit%20Level%205.md)
- [Command reference](../Commands/01%20-%20Linux%20Commands.md)