# Linux File Permissions Practice – Kali Linux

## Project Overview

This project documents a hands-on Linux practice exercise using Kali Linux. The focus was understanding file permissions and learning how to modify them using the `chmod` command.

I explored both **numeric (octal)** and **symbolic** permission methods and used `ls -l` to inspect permission changes.

This was a personal learning exercise aimed at strengthening my Linux command-line fundamentals.

## Objectives

- Understand Linux file permissions.
- Learn the meaning of read (`r`), write (`w`) and execute (`x`).
- Understand the owner, group and others permission categories.
- Practise numeric and symbolic `chmod` syntax.
- Verify permission changes using `ls -l`.

## Commands Practised

### 1. Viewing File Permissions

```bash
ls -l audit
```

Displays the file's permissions, ownership, size and modification details.

### 2. Numeric Permission Method

Numeric permissions use the following values:

| Value | Permission |
|---|---|
| 4 | Read |
| 2 | Write |
| 1 | Execute |

Commands practised:

```bash
chmod 333 audit
chmod 777 audit
chmod 770 audit
```

- `333`: Write and execute permissions for everyone.
- `777`: Full permissions for everyone.
- `770`: Full permissions for owner and group, none for others.

### 3. Symbolic Permission Method

Symbolic permissions use letters to specify the permission category and operation.

**Permission categories:**
- `u` – User/owner
- `g` – Group
- `o` – Others
- `a` – All

**Operators:**
- `+` – Add permissions
- `-` – Remove permissions
- `=` – Set permissions

Commands practised:

```bash
chmod a=rwx audit
chmod a=r audit
chmod u+x audit
chmod g+x audit
chmod o-rwx audit
chmod a-r audit
chmod a=wx audit
chmod o+rw audit
```

I used these commands to experiment with granting, removing and setting permissions for different user categories.

### 4. Verification

After changing permissions, I used:

```bash
ls -l audit
```

This allowed me to observe how the permission string changed after each operation.

## Key Takeaways

- Numeric permissions provide a quick way to assign permissions using octal values.
- Symbolic permissions allow specific changes to individual user categories.
- `chmod` controls file permissions.
- `ls -l` helps inspect and verify permission settings.
- Applying unnecessary permissions can create security risks.

## Tools and Environment

- Operating System: Kali Linux
- Terminal: Kali Linux Terminal
- Commands: `chmod`, `ls -l`

## Project Documentation

The accompanying PDF contains the practical explanation, commands, observations and screenshots from the exercise.

## Conclusion

This exercise helped me become more familiar with Linux file permissions and understand how numeric and symbolic methods work in practice.

I'm continuing to build my Linux fundamentals through hands-on exercises and practical learning.
