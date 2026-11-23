# 🐧 TryHackMe: Linux Room Write-up

![Platform](https://img.shields.io/badge/Platform-TryHackMe-212C42?logo=tryhackme)
![Topic](https://img.shields.io/badge/Topic-Linux%20Fundamentals-blue)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen)

> Hands-on practice with file searching, filesystem navigation, and choosing the right command for the job.

## 📌 Objectives

- Search file contents efficiently with `grep`
- Tell files and directories apart before acting on them
- Navigate nested directories using full paths

## 🔍 1. Searching with `grep`

Searched a text file for the string `THM` and extracted the flag without manual scanning.

```bash
cd ~
grep "THM" filename.txt
```

**Result:** `THM{*****}`

**Why it matters:** `grep` is fundamental to log analysis and incident response. It automates searching that is otherwise slow and error-prone.

## 📂 2. Files vs. Directories

Tried to read a directory with `cat`, which fails because `cat` only works on regular files.

| Target | Use |
|---|---|
| Directory | `ls`, `cd` |
| Regular file | `cat`, `grep` |

**Workflow:** identify with `ls` → confirm type → pick the right command.

## 🧭 3. Navigating Nested Paths

Found the target credential (`*****`) by exploring the directory tree with `ls`, testing path references, and accessing the file by its full path. It took several attempts and refinements.

```bash
ls -l /home/tryhackme/
cat /home/tryhackme/folder1/file.txt
```

## ✅ Key Takeaways

1. **Check the type first.** `ls -l` shows `d` for directories and `-` for regular files.
2. **Use absolute paths** when nesting is deep or uncertain, to avoid traversal errors.
3. **Chain `ls` and `grep`** to find and filter files without manual inspection.

## 🛠️ Command Cheatsheet

```bash
ls -l                       # list with file types and permissions
cd ~                        # go to home directory
cat /full/path/to/file      # read a file via absolute path
grep "pattern" file.txt     # search for a string
ls | grep "keyword"         # filter a directory listing
```

## 🔗 Links

- **Room:** https://tryhackme.com/room/linuxfundamentalspt15vm
- **Profile:**https://tryhackme.com/p/ayissimartial1

---

*Flags and credentials are redacted in line with TryHackMe's no-spoilers policy.*
