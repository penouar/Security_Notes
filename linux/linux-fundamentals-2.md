# 🐧 Linux Fundamentals, Part 2

> TryHackMe room notes. Topics: SSH, files and folders, file types, permissions, users and the Linux folder map.

![Room](https://img.shields.io/badge/TryHackMe-Linux%20Fundamentals%202-red)
![Status](https://img.shields.io/badge/status-done-brightgreen)

---

## 🔌 1. SSH: controlling another computer

**SSH (Secure Shell)** is a protocol that lets me connect to another computer and control it through a terminal. The connection is encrypted.

```bash
ssh username@IP_ADDRESS
# example
ssh tryhackme@10.10.10.10
```

**Why it matters:** SSH is how admins manage servers, and also what attackers try to get into with stolen or weak passwords. (This is the same command I used for Bandit.)

---

## 👀 2. Listing files: `ls` options

| Command | What it does |
|---------|--------------|
| `ls` | Lists files and directories |
| `ls -a` | Shows **hidden** files too |
| `ls -l` | Shows **detailed** information (permissions, owner, size, date) |
| `ls -lh` | Detailed, with **human-readable** sizes (KB, MB) |
| `ls -la` | Detailed **and** hidden files together |

> Files that begin with a dot (`.`) are hidden. Example: `.bash_history`, `.ssh/`.

**Why it matters:** hidden files often hold secrets, like config files, keys and command history. A plain `ls` never shows them.

---

## 🗂️ 3. Working with files and folders

| # | Task | Command | Notes |
|---|------|---------|-------|
| 1 | Create a file | `touch file.txt` | Creates an empty file |
| 2 | Create a folder | `mkdir myfolder` | Creates a new directory |
| 3 | Copy a file | `cp file.txt backup.txt` | Copy into a new name |
| 3b | Copy into a folder | `cp file.txt myfolder/` | The original stays |
| 4 | Move a file | `mv file.txt myfolder/` | The original is gone |
| 5 | Rename a file | `mv oldname.txt newname.txt` | Same command as move |
| 6 | Delete a file | `rm file.txt` | Permanent |
| 7 | Delete an empty folder | `rmdir myfolder` | Only works if empty |
| 7b | Delete a folder and its content | `rm -r myfolder` | Permanent |

💡 **Remember:** `mv` is used for both **moving** and **renaming**.

⚠️ **Careful:** there is no recycle bin in Linux. `rm` deletes for good, and `rm -r` deletes a whole folder. Always check the path first.

Quick practice:
```bash
mkdir demo
touch demo/a.txt
cp demo/a.txt demo/b.txt
mv demo/b.txt demo/c.txt
ls demo
rm -r demo
```

---

## 🔍 4. Identifying file types: `file`

```bash
file filename
file unknown1      # might say: ASCII text
```

It tells me **what kind of file** I'm dealing with, whatever the name or extension says. Possible answers include `ASCII text`, `ELF 64-bit executable` and `PNG image data`.

**Why it matters:** in CTFs and investigations, a file can have a fake extension. `file` shows the real type before I open or run it.

---

## 🔐 5. Permissions

Every file has three groups of permissions:

| Group | Who | Example |
|-------|-----|---------|
| **Owner** | The user who owns the file | `rwx` |
| **Group** | Users who belong to the file's group | `r-x` |
| **Others** | Everyone else | `r--` |

Example: `-rwxr-xr--`

```
-   rwx   r-x   r--
|    |     |     |
|    |     |     └── Others: read only
|    |     └──────── Group: read and execute
|    └────────────── Owner: read, write, execute
└─────────────────── File type (- = file, d = directory)
```

| Letter | Meaning | Number |
|--------|---------|--------|
| `r` | read | 4 |
| `w` | write | 2 |
| `x` | execute | 1 |

So `rwxr-xr--` = **754**. Owner 4+2+1 = 7, group 4+1 = 5, others 4 = 4.

**Why it matters:** wrong permissions are one of the most common security mistakes, like a secret file that everyone can read.

---

## 👤 6. Switching users

```bash
su username
```

`su` (switch user) lets me become another user, if I know their password.

**Why it matters:** attackers try to move from a normal user to a more powerful one, like `root`. This is called privilege escalation.

---

## 🧭 7. Common directories

Linux starts from one folder: the root directory `/`.

| Directory | Purpose | Good to know |
|-----------|---------|--------------|
| `/` | Root directory, the start of the filesystem | Everything lives under it |
| `/root` | Home directory of the **root** user | Not the same as `/` |
| `/home` | Home directories of regular users | Personal files, `.ssh`, history |
| `/etc` | System **configuration** files | `/etc/passwd` lists users |
| `/var` | **Variable** data, like logs | Changes all the time |
| `/var/log` | System and application **log** files | First place to look after an attack |
| `/tmp` | **Temporary** files | Anyone can write here |
| `/bin` | Essential **user** commands | `ls`, `cat`... |
| `/sbin` | Essential **system admin** commands | Used by admins |
| `/usr` | User applications and shared resources | Most installed programs |
| `/dev` | **Device** files | Disks, terminals |
| `/boot` | Files needed to **start** the system | The kernel lives here |

**Why it matters:** `/etc` shows configuration, `/var/log` shows what happened, and `/tmp` is where attackers like to drop files.

---

## 🛡️ Security lessons

1. **Hidden does not mean safe:** `ls -a` reveals dot files.
2. **Check before you open:** use `file` to see the real type of an unknown file.
3. **Permissions matter:** `rwx` for owner, group and others decides who can do what.
4. **`rm` has no undo:** always check the path first.
5. **Know the map:** `/etc` for config, `/var/log` for logs, `/tmp` for temporary files.

---

## ⚡ Cheat sheet

```bash
ssh user@IP          # connect to another machine
ls -la               # list everything, with details
touch f.txt          # create a file
mkdir d              # create a folder
cp a b               # copy
mv a b               # move or rename
rm f.txt             # delete a file
rm -r d              # delete a folder and its content
rmdir d              # delete an empty folder
file f               # what type of file is this?
su user              # switch user
```
