# 🐧 Linux Fundamentals, Part 1

> TryHackMe room notes. Done on the room's practice machine.
> Goal: know the basic commands and see why each one matters for security.

![Room](https://img.shields.io/badge/TryHackMe-Linux%20Fundamentals%201-red)
![Status](https://img.shields.io/badge/status-done-brightgreen)

---

## 🧭 1. Moving around

| Command | What it does | Example |
|---------|--------------|---------|
| `whoami` | Shows which user I am on the system | `whoami` → `tryhackme` |
| `pwd` | **P**rint **w**orking **d**irectory: "where am I?" | `pwd` → `/home/tryhackme` |
| `ls` | Lists what is in the current folder | `ls -l` (long list with permissions) |
| `cd` | **C**hange **d**irectory: moves into a folder | `cd /etc` |

**Why it matters:** the first thing an attacker does on a new machine is `whoami` and `pwd`. It answers "who am I, and where am I?".

---

## 📄 2. Reading and printing

| Command | What it does | Example |
|---------|--------------|---------|
| `echo` | Prints the text I give it | `echo hello` → `hello` |
| `cat` | Shows the content of a file | `cat /etc/passwd` |

---

## 🔎 3. Searching

| Command | What it does | Example |
|---------|--------------|---------|
| `find` | Searches for **files by name** | `find / -name passwords.txt 2>/dev/null` |
| `grep` | Searches **inside** files for a word | `grep root /etc/passwd` |

- `find` looks at **names**. `grep` looks at **content**. This is the most common mix-up.
- `2>/dev/null` throws away the error lines (like "Permission denied"), so I only see real results.

**Why it matters:** attackers use `find` and `grep` to hunt for secrets: passwords, keys, config files. Defenders use them to check that no secrets are lying around.

---

## ⚙️ 4. Running commands together

| Symbol | Meaning | Example |
|--------|---------|---------|
| `&` | Runs the command **in the background**, so I can keep working | `sleep 30 &` |
| `&&` | Runs the second command **only if the first one succeeded** | `cd /tmp && ls` |

If `cd /tmp` fails, then `ls` never runs.

---

## 📝 5. Redirecting output

| Symbol | Meaning | Example |
|--------|---------|---------|
| `>` | Saves output in a file and **overwrites** what was there | `echo hello > a.txt` |
| `>>` | **Adds** output at the end of a file | `echo world >> a.txt` |

Quick test:
```bash
echo hello > a.txt     # a.txt contains: hello
echo world >> a.txt    # a.txt contains: hello, world
cat a.txt
```

⚠️ **Careful:** a single `>` wipes the file. Use `>>` when I want to keep the old content.

**Why it matters:** `>>` is how someone can quietly add a line to a log file or a startup script.

---

## 🛡️ Security lessons

1. **Know where you are:** `whoami` and `pwd` come first.
2. **Secrets are found by search:** `find` + `grep` can reveal passwords quickly, so permissions on secret files must be tight.
3. **Output redirection can change files:** `>` and `>>` can edit or erase important files if I have write access.

---

## ⚡ Cheat sheet

```bash
whoami                        # who am I?
pwd                           # where am I?
ls -l                         # list files with permissions
cd /etc                       # go to /etc
cat file.txt                  # show a file
find / -name file 2>/dev/null # find a file by name
grep word file.txt            # find a word inside a file
cmd1 && cmd2                  # run cmd2 only if cmd1 works
cmd &                         # run in the background
echo hi > f.txt               # write (overwrite)
echo hi >> f.txt              # append
```
