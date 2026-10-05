# Linux: Complete Revision Notes

A single-file knowledge base for rebuilding Linux fundamentals: how it works, why commands behave the way they do, and how it connects to cloud, Docker, DevOps and backend work.

Each major section follows the same pattern where useful: **what it is, why it matters, how it works, commands, what happens, common mistakes, practical scenario, quick recall.** Blocks marked **ServiceNow bridge** map the idea to ITSM/ServiceNow vocabulary.

---

**Checkpoints**

- **1:00:** you should have finished Parts 1–6 (fundamentals through pipes/redirection).
- **2:00:** you should have finished through networking. If behind, compress text utilities and package management.
- **2:45:** stop new material; only recall and assessment.

**Never compress:** fundamentals, filesystem, permissions, users/groups, processes, shell, pipes, grep/find, networking + SSH, services/logs, troubleshooting.

---

## Table of Contents

1. [Linux Fundamentals](#1-linux-fundamentals)
2. [Linux Architecture](#2-linux-architecture)
3. [Filesystem](#3-filesystem)
4. [Navigation and File Operations](#4-navigation-and-file-operations)
5. [Viewing and Manipulating Files](#5-viewing-and-manipulating-files)
6. [Searching](#6-searching)
7. [Pipes and Redirection](#7-pipes-and-redirection)
8. [Users and Groups](#8-users-and-groups)
9. [Permissions](#9-permissions)
10. [Processes](#10-processes)
11. [Services and systemd](#11-services-and-systemd)
12. [Package Management](#12-package-management)
13. [Environment Variables](#13-environment-variables)
14. [Bash and Shell](#14-bash-and-shell)
15. [Networking](#15-networking)
16. [SSH](#16-ssh)
17. [Logs](#17-logs)
18. [Disk and Storage](#18-disk-and-storage)
19. [Monitoring](#19-monitoring)
20. [Text Processing Utilities](#20-text-processing-utilities)
21. [Troubleshooting](#21-troubleshooting)
22. [Linux with Cloud, DevOps and Docker](#22-linux-with-cloud-devops-and-docker)
23. [Command Cheat Sheet](#23-command-cheat-sheet)
24. [Common Mistakes](#24-common-mistakes)
25. [Interview Questions](#25-interview-questions)
26. [Practice Tasks](#26-practice-tasks)
27. [Final Assessment](#27-final-assessment)
28. [Final Revision Checklist and Next Steps](#28-final-revision-checklist-and-next-steps)

---

## 1. Linux Fundamentals

### What is it?

**Linux** is technically only the **kernel**: the core program that manages hardware (CPU, memory, disks, network) and gives other programs a controlled way to use it. When people say "Linux" they usually mean a complete operating system built around that kernel.

A **Linux distribution (distro)** = Linux kernel + system tools (largely from the GNU project) + package manager + init system + default configuration + software repositories.

```text
Distribution = Kernel + GNU tools + shell + package manager + init system (systemd) + config + repos
```

This is why "GNU/Linux" is sometimes used: the kernel is Linux, but commands such as `ls`, `cp`, `grep`, `bash` come from GNU and similar projects.

### Why does it matter?

Almost all cloud VMs, containers, CI runners and production servers run Linux. If you deploy a backend, you will eventually SSH into a Linux box, read logs, check ports and fix permissions.

### Common distributions

| Distro | Family | Where you meet it |
|---|---|---|
| Ubuntu | Debian | Most popular for cloud VMs, tutorials, CI runners, WSL |
| Debian | Debian | Stable base; many Docker images (`debian`, `-slim`) |
| Fedora | Red Hat | Developer desktop; upstream of RHEL |
| RHEL | Red Hat | Enterprise servers; commercial support |
| Amazon Linux | Red Hat-like | Default on AWS EC2; uses `dnf`/`yum` |
| Alpine | Independent | Tiny Docker images; uses `apk` and `musl` libc |

Family matters mostly for **package managers**: Debian family uses `apt`, Red Hat family uses `dnf`/`yum`.

### Why servers use Linux

- Free and open source, no per-server license cost
- Stable, can run for months without reboot
- Lightweight, no GUI needed
- Fully scriptable and automatable
- Strong security and permission model
- Huge ecosystem (Docker, Kubernetes, web servers, databases all built for it)

### Linux vs Windows (high level)

| Aspect | Linux | Windows |
|---|---|---|
| Primary admin interface | Command line | GUI (PowerShell also common) |
| Filesystem | Single tree starting at `/` | Drive letters (`C:\`) |
| Path separator | `/` | `\` |
| Case sensitivity | Case-sensitive (`File` ≠ `file`) | Mostly case-insensitive |
| Config | Plain text files (`/etc`) | Registry + GUI |
| Everything is a... | File (devices, processes are exposed as files) | Mixed |

### CLI vs GUI, terminal vs shell vs Bash

- **CLI** (command line interface): you type commands. Fast, scriptable, works over SSH.
- **GUI**: windows and mouse. Servers usually have none.
- **Terminal**: the window/program that displays text and takes keyboard input.
- **Shell**: the program inside the terminal that **interprets your commands** and launches programs.
- **Bash**: the most common shell ("Bourne Again SHell"). Others: `zsh`, `sh`, `fish`.

```text
Terminal (the window)  ->  Shell (Bash, reads your command)  ->  Program (ls, grep, ...)
```

> **ServiceNow bridge:** Terminal is like the browser tab, the shell is like the platform's script interpreter that processes what you type, and the kernel is like the platform instance itself managing the resources everything else runs on.

### Quick recall

1. What is the difference between Linux and a Linux distribution?
2. Which package manager would you expect on Ubuntu? On Amazon Linux?
3. Difference between terminal and shell?

---

## 2. Linux Architecture

```text
User
 ↓
Shell / Applications
 ↓
System Calls
 ↓
Linux Kernel
 ↓
Hardware
```

### User space vs kernel space

- **Kernel space**: privileged. The kernel runs here and can touch hardware and all memory.
- **User space**: unprivileged. Your shell, `ls`, Java, Nginx all run here. They cannot touch hardware directly.

Programs ask the kernel to do privileged things through **system calls** (syscalls): `open`, `read`, `write`, `fork`, `execve`, `socket`, etc. This is the controlled doorway. A bug in a user program crashes that program, not the whole machine.

### What happens when you run `ls -l /etc`?

1. You type the command in the terminal; the **shell** reads the line.
2. Shell splits it into the program `ls` and arguments `-l`, `/etc`.
3. Shell searches directories in `$PATH` to find the `ls` executable (e.g., `/usr/bin/ls`).
4. Shell asks the kernel (via `fork` + `execve`) to create a **new process** running that program.
5. `ls` makes syscalls (`openat`, `getdents`, `write`) asking the kernel to read the directory and print output.
6. The kernel talks to the filesystem/disk driver and returns data.
7. `ls` writes text to **stdout**, which the terminal shows.
8. The process exits with an **exit status** (0 = success); the shell prints the prompt again.

### Common mistakes

- Thinking Linux = Ubuntu. Ubuntu is one distro.
- Thinking the shell *is* the terminal.

### Quick recall

1. What is a system call?
2. Why can't a normal program write directly to the disk hardware?
3. Walk through what happens when you type `ls`.

---

## 3. Filesystem

### What is it?

Linux has **one directory tree** rooted at `/`. No drive letters. Extra disks are **mounted** into the tree at some directory.

### Directory map

| Path | Contains | Why it exists / examples |
|---|---|---|
| `/` | Root of everything | Top of the tree |
| `/home` | Personal directories of normal users | `/home/diya`: your files, `.bashrc`, `.ssh` |
| `/root` | Home of the **root** user | Separate from `/home` so it works even if `/home` is on another disk |
| `/etc` | System-wide **configuration** files | `/etc/passwd`, `/etc/ssh/sshd_config`, `/etc/nginx/nginx.conf` |
| `/var` | **Variable** data that changes while running | `/var/log` (logs), `/var/lib` (databases, state), `/var/spool` |
| `/tmp` | Temporary files, often cleared on reboot | Scratch data, temp uploads; anyone can write |
| `/usr` | Installed programs, libraries, shared data | `/usr/bin`, `/usr/lib`, `/usr/share` |
| `/bin` | Essential commands | `ls`, `cp`, `bash` (on modern distros a symlink to `/usr/bin`) |
| `/sbin` | System admin commands | `fdisk`, `ip` (also now merged into `/usr/sbin`) |
| `/opt` | Optional / third-party software bundles | Vendor installs, e.g. `/opt/google`, custom app installs |
| `/dev` | **Device files** | `/dev/sda` (disk), `/dev/null` (discard), `/dev/tty` |
| `/proc` | **Virtual** view of running processes and kernel info | `/proc/cpuinfo`, `/proc/meminfo`, `/proc/<PID>/` |
| `/sys` | Virtual interface to kernel devices/drivers | Hardware and kernel parameters |
| `/boot` | Files needed to boot | Kernel image, bootloader (GRUB) |

`/proc` and `/sys` are **not on disk**. The kernel generates them on the fly. This is the "everything is a file" idea in action.

> **Where to look first when debugging:** config in `/etc`, logs in `/var/log`, app data in `/var/lib`, temp junk in `/tmp`.

### Paths

| Symbol | Meaning |
|---|---|
| `/` | Root directory (also the path separator) |
| `~` | Your home directory (`/home/<you>`) |
| `.` | Current directory |
| `..` | Parent directory |
| `-` | Previous directory (with `cd -`) |

- **Absolute path**: starts with `/`, works from anywhere. `/var/log/syslog`
- **Relative path**: relative to where you are now. `../logs/app.log`

```bash
cd /var/log        # absolute
cd ../lib          # relative: up to /var, then into lib
cd ~               # home
cd -               # back to previous directory
```

**`/` vs `~`:** `/` is the top of the whole filesystem; `~` is just your personal home directory.

### Common mistakes

- Typing `cd var/log` (relative) when you meant `cd /var/log` (absolute).
- Forgetting Linux is case-sensitive: `Downloads` ≠ `downloads`.
- Writing to `/tmp` and expecting the data to survive a reboot.

### Quick recall

1. Where would you look for an application's config? Its logs?
2. What is special about `/proc`?
3. What is the difference between `/` and `~`?

---

## 4. Navigation and File Operations

### Commands

| Command | Purpose | Notes |
|---|---|---|
| `pwd` | Print working directory | Where am I? |
| `ls` | List directory contents | |
| `cd` | Change directory | `cd` alone goes home |
| `mkdir` | Make directory | `-p` creates parents |
| `touch` | Create empty file / update timestamp | |
| `cp` | Copy | `-r` for directories |
| `mv` | Move **or rename** | Same command for both |
| `rm` | Remove files | `-r` dirs, `-f` force |
| `rmdir` | Remove **empty** directory | |
| `file` | Detect file type | Doesn't trust the extension |
| `stat` | Detailed metadata | Size, permissions, inode, timestamps |

### Breaking down `ls -lah`

```bash
ls -lah
```

- `ls`: list directory
- `-l`: long format (permissions, owner, group, size, date, name)
- `-a`: include hidden files (names starting with `.`)
- `-h`: human-readable sizes (`4.0K`, `2.3M` instead of bytes)

Flags can be combined: `-lah` = `-l -a -h`.

Sample output:

```text
drwxr-xr-x  2 diya diya 4.0K Oct  4 10:12 projects
-rw-r--r--  1 diya diya  220 Oct  4 10:12 .bashrc
```

Useful extras: `ls -lt` (newest first), `ls -ltr` (oldest first), `ls -R` (recursive), `ls -d */` (directories only).

### Create, copy, move, delete

```bash
mkdir -p lab/logs/archive      # -p: create nested dirs in one go
touch lab/logs/app.log         # create empty file
cp lab/logs/app.log lab/logs/app.log.bak   # copy file
cp -r lab/logs lab/logs_copy   # copy directory (needs -r)
mv lab/logs/app.log.bak lab/logs/archive/  # move into directory
mv lab/logs/app.log lab/logs/app-old.log   # rename (move to new name)
rm lab/logs/app-old.log        # delete file
rm -r lab/logs_copy            # delete directory + contents
rmdir lab/logs/archive         # only works if empty
```

### What happens?

- `rm` does not move to a trash. It removes the directory entry; the data is effectively gone. There is **no undo**.
- `mv` within the same filesystem just changes a directory entry (instant, even for huge files). Across filesystems it copies then deletes.
- `touch` on an existing file only updates its timestamp.

### `file` and `stat`

```bash
file /bin/ls          # ELF 64-bit executable
file notes.txt        # ASCII text
stat notes.txt        # size, inode, permissions, access/modify/change times
```

### Common mistakes

- `rm -rf /` or `rm -rf *` in the wrong directory. Always run `pwd` and `ls` first.
- `cp dir newdir` without `-r` -> "omitting directory".
- Spaces in filenames: `rm my file.txt` tries to delete `my` and `file.txt`. Quote it: `rm "my file.txt"`.
- Overwriting with `cp`/`mv` silently. Use `-i` to be prompted.

### Practical scenario

You need an archive folder for last month's logs: `mkdir -p ~/work/logs/2026-09`, then `mv *.log ~/work/logs/2026-09/`.

### Exercise

Starting in your home directory: create `lab/a/b/c`, create `hello.txt` in `c`, copy it to `lab/a`, rename the copy to `hi.txt`, then delete the entire `lab` tree. Use only relative paths for the first half and absolute paths for the second.

### Quick recall

1. What does `ls -lah` do, flag by flag?
2. How do you rename a file?
3. Why is `rm` dangerous?
4. What does `mkdir -p` do?

---

## 5. Viewing and Manipulating Files

### Which tool when?

| Command | Use it for | Example |
|---|---|---|
| `cat` | Print whole (small) file | `cat config.yml` |
| `less` | Scroll through large file (`q` quit, `/word` search, `G` end) | `less /var/log/syslog` |
| `more` | Older, simpler pager | `more file` |
| `head` | First lines (default 10) | `head -n 5 app.log` |
| `tail` | Last lines (default 10) | `tail -n 50 app.log` |
| `tail -f` | **Follow** a file live | `tail -f app.log` |
| `nl` | Number lines | `nl script.sh` |
| `wc` | Count lines/words/bytes | `wc -l app.log` |
| `sort` | Sort lines | `sort names.txt` |
| `uniq` | Collapse **adjacent** duplicate lines | `sort names.txt \| uniq` |
| `cut` | Extract columns/fields | `cut -d: -f1 /etc/passwd` |
| `tr` | Translate/delete characters | `echo hi \| tr a-z A-Z` |

### `tail -f`: why it matters

Applications append to log files as events happen. `tail -f app.log` keeps the file open and prints new lines the moment they are written. It is the standard way to **watch a service live** while you reproduce a problem. Stop with `Ctrl+C`. `tail -F` also survives log rotation.

```bash
tail -f /var/log/nginx/access.log
tail -n 100 -f app.log          # last 100 lines, then keep following
tail -f app.log | grep ERROR    # live filter
```

### Useful combinations

```bash
wc -l app.log                              # how many lines?
sort -n numbers.txt                        # numeric sort
sort file | uniq -c | sort -nr             # count duplicates, most frequent first
cut -d: -f1,7 /etc/passwd                  # username and shell
cut -d, -f2 data.csv                       # 2nd CSV column
```

Breakdown of `cut -d: -f1 /etc/passwd`:
- `-d:` delimiter is `:`
- `-f1` take field 1
- Output: the username from each line.

### Common mistakes

- Using `cat` on a huge file and flooding the terminal. Use `less`/`head`/`tail`.
- Using `uniq` without `sort` first (it only collapses *adjacent* duplicates).
- `sort` default is alphabetical: `10` comes before `2`. Use `-n` for numbers.

### Practical scenario

A user reports an error at 10:42. Run `tail -f app.log`, reproduce the issue, watch the stack trace appear.

### Quick recall

1. Difference between `cat` and `less`?
2. Why `tail -f` for logs?
3. What does `sort | uniq -c` do?

---

## 6. Searching

### Command overview

| Command | Searches | Example |
|---|---|---|
| `find` | **Files** by name/type/size/time (walks the directory tree live) | `find /var/log -name "*.log"` |
| `locate` | Files by name using a prebuilt database (fast, may be stale; `sudo updatedb`) | `locate nginx.conf` |
| `which` | Which executable runs for a command (searches `$PATH`) | `which python3` |
| `whereis` | Binary, source, man page locations | `whereis ls` |
| `grep` | **Text inside files** | `grep "ERROR" app.log` |

### `find` in depth

```bash
find /var/log -type f -name "*.log"
```

- `find`: the command
- `/var/log`: starting directory; it searches this and everything below
- `-type f`: only regular **f**iles (`d` = directories)
- `-name "*.log"`: filename matches the pattern; `*` is a wildcard (any characters). **Quote it** so the shell doesn't expand it first.
- Output: one matching path per line.

More patterns:

```bash
find . -type d -name "node_modules"      # directories
find / -name "*.conf" 2>/dev/null        # hide "Permission denied" noise
find . -type f -mtime -1                 # modified in last 24h
find . -type f -mmin -30                 # modified in last 30 minutes
find . -type f -size +100M               # larger than 100 MB
find . -name "*.tmp" -delete             # delete matches (careful!)
find . -type f -name "*.log" -exec grep -l "ERROR" {} \;   # run command per file
```

### `grep` in depth

Syntax: `grep [options] "pattern" file(s)`

| Option | Meaning | Example |
|---|---|---|
| (none) | Lines containing pattern | `grep "ERROR" app.log` |
| `-i` | Ignore case | `grep -i "error" app.log` |
| `-n` | Show line numbers | `grep -n "ERROR" app.log` |
| `-r` | Recursive through directories | `grep -r "TODO" src/` |
| `-v` | **Invert**: lines NOT matching | `grep -v "DEBUG" app.log` |
| `-c` | Count matching lines | `grep -c ERROR app.log` |
| `-l` | Only filenames that match | `grep -rl "password" /etc` |
| `-E` | Extended regex (`\|`, `+`, `?`) | `grep -E "ERROR\|WARN" app.log` |
| `-A n` / `-B n` | Context lines after/before | `grep -A 3 "Exception" app.log` |

### Basic regex (enough for daily use)

| Symbol | Meaning | Example |
|---|---|---|
| `.` | Any single character | `h.t` matches `hat`, `hot` |
| `*` | Zero or more of previous | `ab*` matches `a`, `ab`, `abbb` |
| `^` | Start of line | `^ERROR` |
| `$` | End of line | `failed$` |
| `[]` | One of the characters inside | `[0-9]`, `[aeiou]` |

```bash
grep "^2026-10" app.log            # lines starting with a date
grep -E "ERROR|FATAL" app.log      # either word
grep -v "^#" config.conf           # skip comment lines
grep -rn "DB_HOST" /etc            # find where a setting is defined
```

### Combined task: all `.log` files containing `ERROR`

```bash
grep -rl "ERROR" /var/log --include="*.log"
# or
find /var/log -type f -name "*.log" -exec grep -l "ERROR" {} \;
```

### Common mistakes

- Unquoted wildcard: `find . -name *.log` can be expanded by the shell before `find` sees it.
- Forgetting `-r` when searching a directory with `grep`.
- Using `|` with plain `grep` and forgetting `-E`.
- Not hiding permission errors when searching `/`: add `2>/dev/null`.

### Practical scenario

The app can't connect to the DB. `grep -rn "DB_HOST" /etc /opt/myapp` shows where the host is configured.

> **ServiceNow bridge:** `grep` is like the global text search across logs; `find` is like filtering a table by attribute (name, size, updated-on).

### Quick recall

1. Difference between `find` and `grep`?
2. What does `grep -v` do?
3. What does `^ERROR` match?
4. Write a command to count lines containing "timeout" in `app.log`.

---

## 7. Pipes and Redirection

### The three standard streams

Every process starts with three open **file descriptors**:

| Name | FD | Default | Purpose |
|---|---:|---|---|
| stdin | 0 | keyboard | Input |
| stdout | 1 | terminal | Normal output |
| stderr | 2 | terminal | Error messages |

Because stdout and stderr are separate, you can send normal output and errors to different places.

### Operators

| Operator | Meaning | Example |
|---|---|---|
| `>` | Redirect stdout to file (**overwrite**) | `ls > files.txt` |
| `>>` | Redirect stdout, **append** | `echo hi >> notes.txt` |
| `<` | Take stdin from file | `sort < names.txt` |
| `2>` | Redirect stderr (overwrite) | `find / -name x 2> errors.log` |
| `2>>` | Redirect stderr, append | `cmd 2>> errors.log` |
| `&>` | stdout + stderr together (Bash) | `cmd &> all.log` |
| `2>&1` | Send stderr to wherever stdout goes | `cmd > all.log 2>&1` |
| `\|` | Pipe: stdout of left becomes stdin of right | `ps aux \| grep java` |
| `/dev/null` | Black hole; discards anything written | `cmd 2>/dev/null` |

### Pipe

```bash
command1 | command2
```

The kernel connects command1's stdout directly to command2's stdin. Nothing is written to a file in between. Data streams through.

```bash
ps aux | grep java
```

- `ps aux` prints every process, one per line, to stdout.
- The pipe feeds those lines into `grep java`.
- `grep` prints only lines containing `java`.
- Note: the `grep java` process itself often appears too. Use `ps aux | grep [j]ava` or `pgrep -a java`.

### Redirection

```bash
command > output.txt        # normal output into the file (replaces content)
command 2> error.log        # only errors into the file
command > out.txt 2> err.txt   # split streams
command > all.log 2>&1      # both to one file (order matters!)
command &> all.log          # Bash shortcut
```

### Combinations

```bash
cat app.log | grep ERROR | wc -l                  # how many errors
grep ERROR app.log | sort | uniq -c | sort -nr    # most common error lines
find / -name "*.conf" 2>/dev/null | head          # no noise, first 10 results
./deploy.sh > deploy.log 2>&1                      # full run log
```

### Common mistakes

- `>` **overwrites without warning**. Use `>>` to append.
- `cmd 2>&1 > file` is not the same as `cmd > file 2>&1`. Redirections are processed left to right; the second form is the correct "both to file".
- Expecting `sudo echo "x" > /etc/file` to work: the **redirect is done by your shell**, not by sudo. Use `echo "x" | sudo tee /etc/file`.
- Thinking a pipe passes errors. By default only stdout goes through; stderr still hits the terminal.

### Practical scenario

Nightly job output goes to a file, errors separately:

```bash
./backup.sh > backup.out 2> backup.err
```

> **ServiceNow bridge:** stdout/stderr split is like info vs. error log levels (`gs.info` vs `gs.error`), and a pipeline is like an integration flow where each step's output feeds the next.

### Quick recall

1. What are stdin, stdout, stderr and their FD numbers?
2. Difference between `>` and `>>`?
3. Explain `ps aux | grep java` step by step.
4. What does `2>/dev/null` do?

---

## 8. Users and Groups

### What are they?

Linux is **multi-user**. Every process and file belongs to a user and a group, and the kernel uses that to decide who may do what.

- **User**: identity, with a numeric **UID**.
- **Group**: a set of users, with a numeric **GID**, used to share access.
- **root**: UID 0, the superuser; can do anything, bypasses permission checks.

### Key files

| File | Contents |
|---|---|
| `/etc/passwd` | One line per user: `name:x:UID:GID:comment:home:shell` (world-readable; not actually containing passwords) |
| `/etc/group` | Groups and their members: `name:x:GID:members` |
| `/etc/shadow` | **Hashed** passwords and aging info; readable only by root. Never copy, share or commit it |

```bash
cut -d: -f1,3,7 /etc/passwd     # username, UID, shell
```

Normal users typically have UID >= 1000; system/service accounts (e.g. `www-data`, `postgres`) are lower and usually have no login shell.

### Commands

| Command | Purpose |
|---|---|
| `whoami` | Current username |
| `id` | UID, GID, and all groups |
| `who` | Who is logged in |
| `w` | Who is logged in + what they're doing, load average |
| `groups` | Groups of a user |
| `su - user` | Switch to another user (login shell) |
| `sudo cmd` | Run **one command** as root (or another user) |

```bash
id
# uid=1000(diya) gid=1000(diya) groups=1000(diya),27(sudo),999(docker)
```

### sudo and least privilege

`sudo` runs a single command with elevated rights, after checking `/etc/sudoers` (edit with `visudo`). It also **logs** who ran what.

**Why not run everything as root?**
- One typo (`rm -rf`) can destroy the system.
- Any compromised process running as root gives the attacker everything.
- No audit trail of who did what.

**Principle of least privilege:** give each user/process only the access it needs. Services run as dedicated low-privilege users.

### Common mistakes

- Logging in as root over SSH for routine work.
- `sudo` in front of everything "to make errors go away" instead of fixing ownership.
- Adding yourself to a group (e.g. `docker`) and forgetting to log out/in; group changes apply at next login.

> **ServiceNow bridge:** UID/group/sudo map to user records, groups and roles. `root` is like `admin`/`maint`, and least privilege is the same principle as granting a role only what the task needs. `/etc/sudoers` is conceptually an ACL for elevation.

### Quick recall

1. What is UID 0?
2. What does `sudo` do and why prefer it over logging in as root?
3. Which file holds password hashes and why is it restricted?

---

## 9. Permissions

### Reading `-rwxr-xr--`

```text
-   rwx   r-x   r--
│    │     │     │
│    │     │     └── others (everyone else): read only
│    │     └──────── group: read + execute
│    └────────────── owner (user): read + write + execute
└─────────────────── file type
```

**File type (first character):** `-` regular file, `d` directory, `l` symlink.

A full `ls -l` line:

```text
-rwxr-xr-- 1 diya devs 2048 Oct 4 10:00 deploy.sh
            │    │    │
            │    │    └ size
            │    └ group owner
            └ user owner
```

### r, w, x meaning

| Perm | On a **file** | On a **directory** |
|---|---|---|
| `r` (read) | Read contents | List names inside (`ls`) |
| `w` (write) | Modify contents | Create/delete/rename entries inside |
| `x` (execute) | Run it as a program | **Enter/traverse** it (`cd`, access things inside) |

**Why directories need `x`:** a directory is a list mapping names to files. To reach `dir/file` the kernel must "pass through" `dir`; that is the execute bit. Without `x`, you can't `cd` into it or open files inside it, even if you know their names. Without `r` but with `x`, you can open a known file but can't list names.

### Numeric (octal) permissions

```text
r = 4    w = 2    x = 1
```

Add per class (owner, group, others):

| Number | Calculation | Meaning |
|---:|---|---|
| 7 | 4+2+1 | rwx |
| 6 | 4+2 | rw- |
| 5 | 4+1 | r-x |
| 4 | 4 | r-- |
| 0 | none | --- |

| Mode | Symbolic | Typical use |
|---|---|---|
| `755` | `rwxr-xr-x` | Scripts, executables, public directories |
| `644` | `rw-r--r--` | Normal files |
| `700` | `rwx------` | Private directory (`~/.ssh`) |
| `600` | `rw-------` | Private file (SSH private key, `authorized_keys`) |
| `400` | `r--------` | Read-only secret (`key.pem`) |

### chmod

```bash
# Symbolic: who (u g o a) + operator (+ - =) + permission (r w x)
chmod u+x deploy.sh        # give owner execute
chmod g+w shared.txt       # give group write
chmod o-r secret.txt       # remove read from others
chmod a+r readme.txt       # everyone can read
chmod u=rwx,g=rx,o= file   # set exactly

# Numeric
chmod 755 deploy.sh
chmod 644 notes.txt
chmod 700 ~/.ssh

# Recursive
chmod -R 755 public/       # careful: applies same mode to files AND dirs
```

### chown and chgrp

```bash
sudo chown diya file.txt              # change owner
sudo chown diya:devs file.txt         # owner and group
sudo chown -R www-data:www-data /var/www/site
sudo chgrp devs file.txt              # change group only
```

Only root can change a file's owner. The owner (or root) can chmod.

### Running a script: the classic permission flow

```bash
./deploy.sh          # bash: Permission denied
ls -l deploy.sh      # -rw-r--r--  (no x)
chmod +x deploy.sh
./deploy.sh          # works
```

### sudo vs chmod

- `chmod` changes the **file's** permission rules. Fix this when the file is wrongly configured.
- `sudo` runs **your command** with elevated rights. Use for legitimately privileged actions (editing `/etc`, installing packages).
- Using `sudo` to bypass a permission problem you should fix with `chown`/`chmod` is a bad habit. Never `chmod 777` as a fix: it lets everyone read, write and execute.

### Common permission errors

| Error | Likely cause | Check |
|---|---|---|
| `Permission denied` running `./script.sh` | Missing `x` bit | `ls -l`, `chmod +x` |
| `Permission denied` on `cd dir` | Missing `x` on directory (or a parent) | `ls -ld dir`, `namei -l path` |
| `Permission denied` writing a file | No `w`, or wrong owner | `ls -l`, `id` |
| `WARNING: UNPROTECTED PRIVATE KEY FILE` | SSH key too open | `chmod 400 key.pem` |
| App can't write to its log directory | Service user isn't owner | `chown -R appuser: /var/log/myapp` |

### Troubleshooting flow: "Permission denied"

1. Who am I? `id`
2. Who owns the target, what are the bits? `ls -l target` (and `ls -ld` on parent directories)
3. Do the directories **above** it have `x` for me? `namei -l /full/path`
4. Which user is the *process* running as? `ps -o user,cmd -p PID`
5. Fix the narrowest thing: `chmod` / `chown` / group membership; use `sudo` only if the action is legitimately privileged.

### Exercises

1. What octal is `rwxr-x---`? (750)
2. Write the command to make `run.sh` executable only by its owner and readable by nobody else.
3. A directory is `drw-r--r--`. Can you `cd` into it? Why or why not?
4. Make `/srv/app/uploads` owned by user `appuser` and group `appgroup`, recursively.

> **ServiceNow bridge:** read/write/execute with owner/group/others is like ACLs: operation (read/write/create/delete) evaluated against role/group/condition. The Linux version is much simpler and is checked by the kernel on every file access.

### Quick recall

1. What does `chmod 755` mean?
2. Why do directories need execute permission?
3. What do `r`, `w`, `x` mean on a directory?
4. Why is `chmod 777` a bad fix?

---

## 10. Processes

### What is it?

A **process** is a running instance of a program. Starting `java -jar app.jar` creates a process with its own memory, an owner, and open files.

| Term | Meaning |
|---|---|
| PID | Process ID, unique number for each running process |
| PPID | Parent PID: the process that started it |
| PID 1 | First process (`systemd` on modern systems); parent of all |
| Foreground | Occupies the terminal until it finishes |
| Background | Runs while you keep using the terminal |
| Daemon | Background process meant to run continuously (see Services) |

### Process states (basic)

| Code | State | Meaning |
|---|---|---|
| `R` | Running | On CPU or ready to run |
| `S` | Sleeping | Waiting for an event (normal, most processes) |
| `D` | Uninterruptible sleep | Usually waiting on disk/network I/O; can't be killed easily |
| `T` | Stopped | Paused (e.g. `Ctrl+Z`) |
| `Z` | Zombie | Finished, but parent hasn't collected its exit status |

### Commands

```bash
ps                    # processes in this terminal
ps aux                # all processes (a=all users, u=user-oriented, x=no terminal)
ps -ef                # alternative full listing (shows PPID)
ps -p 1234 -o pid,ppid,user,%cpu,%mem,cmd
top                   # live view (q to quit; P sort CPU, M sort memory)
htop                  # friendlier top (may need install)
pgrep java            # PIDs of processes named java
pgrep -a java         # with full command line
pidof nginx           # PID(s) of a program
kill 1234             # ask process to terminate (SIGTERM)
kill -9 1234          # force kill (SIGKILL)
pkill java            # kill by name (SIGTERM)
```

`ps aux` columns: `USER PID %CPU %MEM VSZ RSS TTY STAT START TIME COMMAND`.

### Foreground, background, jobs

```bash
sleep 300            # foreground; terminal blocked
# Ctrl+Z             # suspend it
bg                   # resume in background
jobs                 # list jobs in this shell
fg %1                # bring job 1 to foreground
sleep 300 &          # start directly in background
nohup ./app.sh > app.log 2>&1 &    # survive terminal close
```

Jobs belong to **your shell session**. For long-running programs on servers use a service manager (systemd), `tmux`/`screen`, or `nohup`.

### Signals

A **signal** is a message the kernel/another process sends to a process.

| Signal | Number | Meaning | Can be caught? |
|---|---:|---|---|
| `SIGTERM` | 15 | "Please terminate" (default for `kill`) | Yes: process can clean up |
| `SIGKILL` | 9 | Immediately destroyed by kernel | **No** |
| `SIGHUP` | 1 | Terminal hung up; many daemons reload config | Yes |
| `SIGINT` | 2 | Interrupt (what `Ctrl+C` sends) | Yes |

### Why not `kill -9` first?

`SIGTERM` lets the process close files, flush buffers, finish transactions, release locks and remove temp files. `SIGKILL` gives it no chance: you risk corrupted data, leftover lock/PID files and orphaned child processes. Correct order: `kill PID`, wait a few seconds, check `ps`, and only then `kill -9 PID` if it is truly hung.

### What happens?

`kill 1234` does not directly "kill" anything: it asks the kernel to deliver SIGTERM to process 1234. The process's signal handler runs (or the default action terminates it).

### Common mistakes

- `kill -9` as a reflex.
- Killing the wrong PID: always verify with `ps -p PID -o cmd`.
- `pkill java` kills **every** Java process. Be specific (`pkill -f myapp.jar`).
- Starting a long job in an SSH session with `&` and losing it when the session drops.

### Practical scenario

"Java app is hung." `pgrep -a java` -> find PID -> `kill PID` -> wait -> `ps -p PID` -> if still there, `kill -9 PID` -> restart via service manager.

> **ServiceNow bridge:** a process is like a running transaction/thread on a node; PID like a session/transaction ID. `top` is like the node's performance/stats page. A hung process you must terminate is like cancelling a runaway transaction.

### Quick recall

1. What are PID and PPID?
2. Difference between `kill` and `kill -9`?
3. What does `Ctrl+C` send?
4. How do you run a command in the background and bring it back?

---

## 11. Services and systemd

### What is it?

A **service** is a long-running program managed by the system (web server, database, SSH daemon). A **daemon** is a background process, by convention named with a trailing `d` (`sshd`, `systemd`). **systemd** is the init system (PID 1) that starts services at boot, restarts them if they crash, and tracks their status and logs. `systemctl` is the command to control it.

**Process vs service:** a *process* is any running program. A *service* is a process (or group) that systemd **manages** with a defined lifecycle: start at boot, auto-restart, dependencies, logging.

### Commands

```bash
systemctl status nginx          # is it running? recent logs, PID, since when
sudo systemctl start nginx      # start now
sudo systemctl stop nginx       # stop now
sudo systemctl restart nginx    # stop + start (brief downtime)
sudo systemctl reload nginx     # re-read config without full restart (if supported)
sudo systemctl enable nginx     # start automatically at boot
sudo systemctl disable nginx    # don't start at boot
sudo systemctl enable --now nginx   # enable + start together
systemctl is-active nginx
systemctl is-enabled nginx
systemctl list-units --type=service --state=failed
```

### start vs enable (critical)

| Command | Affects | Survives reboot? |
|---|---|---|
| `start` | **Right now** | No |
| `enable` | **Next boot** | Yes (but doesn't start it now) |

You often need both: `enable --now`. After a reboot a service that was only `start`ed will not come back; one only `enable`d won't be running until reboot.

### Service unit file (conceptual)

Located in `/etc/systemd/system/myapp.service`:

```ini
[Unit]
Description=My Spring Boot App
After=network.target

[Service]
User=appuser
ExecStart=/usr/bin/java -jar /opt/myapp/app.jar
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

After editing: `sudo systemctl daemon-reload`, then `sudo systemctl restart myapp`.

### Practical scenario: is the web server running?

```bash
systemctl status nginx          # active (running)? or failed?
systemctl is-enabled nginx      # will it survive reboot?
journalctl -u nginx -n 50       # why did it fail?
ss -tulnp | grep :80            # is it listening on port 80?
```

### Common mistakes

- Starting but not enabling, then losing the service after reboot.
- Editing a unit file and forgetting `daemon-reload`.
- Running the app manually with `java -jar ... &` on a server instead of making it a service.

> **ServiceNow bridge:** systemd is like the platform's scheduler/agent supervisor: a MID Server on Linux is typically run as a service so it starts at boot and restarts on failure. `status` is like checking MID Server status; `journalctl -u` is like reading its agent log.

### Quick recall

1. Difference between `systemctl start` and `enable`?
2. Difference between a process and a service?
3. What command shows why a service failed?

---

## 12. Package Management

### Concepts

- **Package**: bundled software (binaries, config, metadata).
- **Repository**: server hosting packages; your package manager downloads from it.
- **Dependency**: another package that this one needs; the manager installs them automatically.
- **Package manager**: tool that installs, updates, removes software and resolves dependencies.

### Debian/Ubuntu: `apt`

```bash
sudo apt update              # refresh the package INDEX (doesn't install anything)
sudo apt upgrade             # upgrade installed packages
sudo apt install nginx       # install
sudo apt remove nginx        # remove (keep config)
sudo apt purge nginx         # remove + config
sudo apt autoremove          # remove unused dependencies
apt search nginx             # search
apt show nginx               # details
dpkg -l | grep nginx         # installed?
```

`update` vs `upgrade`: update refreshes the *list* of what's available; upgrade actually installs newer versions. Run `update` first.

### RHEL / Fedora / Amazon Linux: `dnf` / `yum`

```bash
sudo dnf install nginx       # `yum` on older systems; dnf is the modern replacement
sudo dnf remove nginx
sudo dnf update
dnf search nginx
```

### Common mistakes

- Installing without `apt update` first -> "unable to locate package" or old versions.
- Forgetting `sudo`.
- Using `apt` on Amazon Linux or `dnf` on Ubuntu (wrong family).
- `curl | sudo bash` from untrusted URLs.

### Quick recall

1. What is a repository?
2. `apt update` vs `apt upgrade`?
3. Which tool on Amazon Linux?

---

## 13. Environment Variables

### What are they?

Key-value settings inherited by every program the shell starts. Programs read them to configure themselves.

```bash
env                    # list all environment variables
printenv HOME          # print one
echo "$HOME"           # print a variable's value
export APP_ENV=prod    # set AND make it available to child processes
```

### Important variables

| Variable | Meaning |
|---|---|
| `$HOME` | Your home directory |
| `$USER` | Current username |
| `$SHELL` | Your login shell |
| `$PWD` | Current directory |
| `$PATH` | Colon-separated list of directories searched for commands |

### PATH

When you type `python3`, the shell searches each directory in `$PATH` left to right until it finds an executable with that name.

```bash
echo $PATH
# /usr/local/bin:/usr/bin:/bin:/home/diya/.local/bin

export PATH="$PATH:/opt/myapp/bin"     # append a directory
export PATH="/opt/myapp/bin:$PATH"     # prepend (takes priority)
which myapp                            # which one will run
```

`export PATH=...` modifies PATH **for this shell and its children only**. To make it permanent, add the line to `~/.bashrc` (or `~/.profile`) and run `source ~/.bashrc`.

`VAR=value` (without `export`) creates a **shell variable** visible only in the current shell, not to programs it launches.

### Why environment variables matter in deployment

- **Configuration** differs per environment (dev/test/prod) without changing code: `SPRING_PROFILES_ACTIVE=prod`, `DB_HOST`, `PORT`.
- **Secrets** (API keys, DB passwords) kept out of source code: `DB_PASSWORD`.
- Standard way to configure **Docker containers**, **Kubernetes pods**, **CI/CD pipelines** and cloud services.
- Caution: never commit them to Git; avoid printing them in logs.

> **ServiceNow bridge:** environment variables are like system properties: externalised configuration that changes behaviour per instance without changing the code/update set.

### Common mistakes

- Setting a variable without `export`, then wondering why the program can't see it.
- Overwriting PATH (`PATH=/opt/bin`) and losing all commands. Always include `$PATH`.
- Expecting a variable set in one terminal to exist in another.
- `command not found` because the directory isn't in PATH.

### Quick recall

1. What is PATH and how is it used?
2. Difference between `VAR=x` and `export VAR=x`?
3. Why are env vars used for secrets/config?

---

## 14. Bash and Shell

### Command anatomy

```bash
ls -l /var/log
│   │  └── argument (what to act on)
│   └───── option/flag (how to behave)
└───────── command
```

### Variables and quoting

```bash
name="Diya"            # no spaces around =
echo "$name"           # Diya
echo "Hello, $name"    # Hello, Diya  (double quotes expand variables)
echo 'Hello, $name'    # Hello, $name (single quotes are literal)
```

| Quotes | Variables expanded? | Use for |
|---|---|---|
| `"..."` | Yes | Most strings; protects spaces |
| `'...'` | No | Literal text |

Always quote variables (`"$var"`) to survive spaces and empty values.

### Command substitution and exit status

```bash
today=$(date +%F)              # run a command, capture its output
echo "Backup for $today"
echo "Files: $(ls | wc -l)"

ls /nonexistent
echo $?                        # exit status of last command: 0 = success, non-zero = failure
```

Chaining based on success:

```bash
mkdir build && cd build        # run second only if first succeeds
cmd1 || echo "cmd1 failed"     # run second only if first fails
cmd1 ; cmd2                    # run both regardless
```

### Script basics

```bash
#!/bin/bash
# Shebang: tells the kernel which interpreter runs this file
```

Make it executable (`chmod +x script.sh`) and run `./script.sh`.

| Item | Meaning |
|---|---|
| `$0` | Script name |
| `$1`, `$2` | Positional arguments |
| `$@` | All arguments (each preserved) |
| `$#` | Number of arguments |
| `$?` | Exit status of last command |

### if, for, while, functions

```bash
#!/bin/bash

if [ "$1" = "start" ]; then
  echo "Starting"
elif [ -f "$1" ]; then
  echo "$1 is a file"
else
  echo "Unknown"
fi

for f in *.log; do
  echo "Processing $f"
done

count=1
while [ "$count" -le 3 ]; do
  echo "Attempt $count"
  count=$((count + 1))
done

greet() {
  echo "Hello, $1"
}
greet "Diya"
```

Common test operators: `-f` file exists, `-d` directory exists, `-z` string empty, `-eq -ne -lt -gt -le -ge` numeric comparison, `=` `!=` string comparison.

### Example script: simple health check

```bash
#!/bin/bash
# usage: ./check.sh <service-name>

if [ $# -ne 1 ]; then
  echo "Usage: $0 <service-name>"
  exit 1
fi

service="$1"

if systemctl is-active --quiet "$service"; then
  echo "$service is running"
else
  echo "$service is NOT running"
  exit 2
fi
```

### Common mistakes

- Spaces around `=` in assignment (`name = "x"` is an error).
- Missing spaces inside `[ ... ]`.
- Unquoted variables with spaces.
- Forgetting `chmod +x`, or `#!/bin/bash` missing.
- Windows line endings (CRLF) in scripts -> `bad interpreter`. Fix with `dos2unix`.

### Practical scenario

A deploy script takes an environment argument, validates it with `$#`, builds, and exits non-zero on failure so CI marks the job failed.

### Quick recall

1. Single vs double quotes?
2. What does `$(...)` do? What does `$?` hold?
3. What do `$1`, `$@`, `$#` mean?
4. What does `#!/bin/bash` do?

---

## 15. Networking

### Core concepts

| Term | Meaning |
|---|---|
| IP address | Network address of a machine (`192.168.1.10`) |
| Private IP | Reachable only inside a network (`10.x.x.x`, `172.16–31.x.x`, `192.168.x.x`) |
| Public IP | Reachable from the internet |
| localhost / `127.0.0.1` | "This machine itself" (loopback); never leaves the host |
| Port | Number (0–65535) identifying a specific service on a host. IP gets you to the machine, port gets you to the program |
| TCP | Reliable, ordered, connection-based (HTTP, SSH, databases) |
| UDP | Fast, no delivery guarantee (DNS queries, streaming, some VPNs) |
| DNS | Translates names (`example.com`) into IP addresses |
| Hostname | Name of the machine |

Common ports: 22 SSH, 80 HTTP, 443 HTTPS, 3306 MySQL, 5432 PostgreSQL, 6379 Redis, 8080 common app/dev port.

### Commands

```bash
ip addr                      # show IP addresses (modern replacement for ifconfig)
ip route                     # routing table / default gateway
hostname                     # machine name
hostname -I                  # IP addresses
ping -c 4 google.com         # is the host reachable? (-c count)
curl http://localhost:8080   # make an HTTP request
curl -I https://example.com  # headers only
curl -v URL                  # verbose: see the whole exchange
wget URL                     # download a file
ss -tuln                     # listening sockets
ss -tulnp                    # + process (needs sudo for others' processes)
netstat -tuln                # older equivalent of ss
nslookup example.com         # DNS lookup
dig example.com              # more detailed DNS query
traceroute example.com       # path packets take
```

`ss -tuln`: `-t` TCP, `-u` UDP, `-l` listening only, `-n` numeric (no name resolution), `-p` show process.

### `curl http://localhost:8080` explained

- `curl`: command-line HTTP client
- `http://`: use the HTTP protocol
- `localhost`: this same machine (resolves to `127.0.0.1`)
- `8080`: connect to the program **listening on port 8080**
- Result: an HTTP request goes to your own machine's port 8080 and the app's response prints to stdout.

### Bind address matters

`ss -tuln` showing `127.0.0.1:8080` means the app only accepts **local** connections; `0.0.0.0:8080` (or `*:8080`) means it accepts connections on all interfaces. A common reason an app works with `curl localhost` but is unreachable from outside.

### Practical: "Port 8080 isn't responding"

```bash
ss -tulnp | grep 8080          # is anything listening? which process? bound to which address?
ps aux | grep [j]ava           # is the app process running?
curl -v http://localhost:8080  # does it respond locally?
sudo systemctl status myapp    # service state
journalctl -u myapp -n 100     # errors?
sudo ufw status                # (Ubuntu) local firewall
# also check cloud security group / NSG for inbound 8080
```

Reasoning order: not running -> not listening -> listening on wrong address -> firewall/security group -> app-level error.

### Common mistakes

- Confusing `localhost` on your laptop with `localhost` on the server.
- Forgetting cloud security groups also filter traffic.
- Using `ping` to test a port: ping tests reachability (ICMP), not whether a TCP port is open. Use `curl`, `nc -zv host port`, or `ss`.
- DNS issue mistaken for network issue: try the IP address directly.

### Quick recall

1. What do IP and port each identify?
2. Meaning of `127.0.0.1` vs `0.0.0.0`?
3. Which command shows what is listening on a port?
4. TCP vs UDP?

---

## 16. SSH

### What is it?

**SSH (Secure Shell)** gives you an encrypted remote shell on another machine. It is client/server: the server runs `sshd` and listens on **port 22**; your laptop runs the `ssh` client.

### Authentication

- **Password**: type a password. Weak and brute-forceable; often disabled on servers.
- **Key-based**: you hold a **private key** (secret, never shared); the server holds your **public key** in `~/.ssh/authorized_keys`. At login the server challenges you; only the matching private key can answer, and the private key itself is never sent.

```text
Your laptop (private key)
    ↓
Internet (encrypted channel)
    ↓
Cloud VM (sshd, public key in ~/.ssh/authorized_keys)
    ↓
Authenticated
    ↓
Linux shell as that user
```

### Commands

```bash
ssh user@server                       # connect (default port 22)
ssh -i key.pem ubuntu@203.0.113.10    # with specific private key
ssh -p 2222 user@server               # non-default port
ssh-keygen -t ed25519 -C "diya@laptop"    # generate key pair
ssh-copy-id user@server               # install your public key on server
scp file.txt user@server:/tmp/        # copy local -> remote
scp user@server:/var/log/app.log .    # remote -> local
scp -r dir/ user@server:/opt/         # directory
```

### Key files and permissions

| Path | Purpose | Required mode |
|---|---|---|
| `~/.ssh/` | SSH config directory | `700` |
| `~/.ssh/id_ed25519` | Your **private** key | `600` |
| `~/.ssh/id_ed25519.pub` | Your public key (shareable) | `644` |
| `~/.ssh/authorized_keys` | Public keys allowed to log in (on the server) | `600` |
| `~/.ssh/known_hosts` | Servers you've connected to before (host fingerprints) | normal |
| `/etc/ssh/sshd_config` | Server configuration | root-owned |

Cloud-provided key files must be `chmod 400 key.pem` or SSH refuses to use them.

### Typical cloud VM workflow

1. Create VM in cloud console; download `key.pem` (or add your public key).
2. Ensure the security group/firewall allows inbound TCP **22** from your IP.
3. `chmod 400 key.pem`
4. `ssh -i key.pem ubuntu@<public-ip>` (default user varies: `ubuntu`, `ec2-user`, `admin`)
5. First time: confirm host fingerprint -> saved in `known_hosts`.
6. You are now in a shell on the VM.

### Practical: "SSH connection isn't working"

| Symptom | Likely cause | Check |
|---|---|---|
| `Connection timed out` | Firewall/security group blocks 22, wrong IP, VM down | Security group, public IP, VM state |
| `Connection refused` | Reachable, but `sshd` not running/listening | `systemctl status sshd` (on console), `ss -tlnp \| grep :22` |
| `Permission denied (publickey)` | Wrong key, wrong user, key not in `authorized_keys`, bad permissions | `ssh -v`, correct username, `ls -l ~/.ssh` |
| `UNPROTECTED PRIVATE KEY FILE` | Key file too open | `chmod 400 key.pem` |
| `Host key verification failed` | Server rebuilt / IP reused | Remove old entry: `ssh-keygen -R host` |

Use `ssh -v user@host` for verbose debugging.

### Common mistakes

- Sharing the **private** key instead of the public one.
- Wrong default username for the AMI/image.
- Leaving password login and root login enabled on public servers.
- Overly open permissions on `~/.ssh` or the key.

> **ServiceNow bridge:** SSH is how you'd reach the Linux host running your MID Server or an integration endpoint to inspect agent logs and processes, instead of using the platform UI.

### Quick recall

1. What are the roles of the public and private keys?
2. Which port does SSH use?
3. What does `Connection timed out` vs `Connection refused` tell you?
4. Why `chmod 400 key.pem`?

---

## 17. Logs

### Why logs matter

Logs are the first evidence of what happened: errors, crashes, auth attempts, request history. Nearly all production debugging starts with logs.

### Where logs live

| Location | Contents |
|---|---|
| `/var/log/syslog` (Debian/Ubuntu), `/var/log/messages` (RHEL family) | General system messages |
| `/var/log/auth.log` / `/var/log/secure` | Authentication, sudo, SSH logins |
| `/var/log/nginx/`, `/var/log/apache2/` | Web server access and error logs |
| `/var/log/<app>/` | Application logs |
| journald (binary) | systemd's central log, read with `journalctl` |

### Commands

```bash
less /var/log/syslog
tail -n 100 /var/log/syslog
tail -f /var/log/nginx/error.log
grep -i "error" /var/log/syslog | tail
dmesg | tail                       # kernel messages (hardware, OOM killer, disk errors)
dmesg -T | grep -i "out of memory"

journalctl                         # everything
journalctl -u nginx                # one service
journalctl -u nginx -n 100         # last 100 lines
journalctl -u nginx -f             # follow live
journalctl -u nginx --since "1 hour ago"
journalctl -p err -b               # errors since this boot
journalctl --since "2026-10-05 09:00" --until "2026-10-05 10:00"
```

### Reading logs well

- Start from the **latest** entries and the **time** of the incident.
- Look for the *first* error, not the last symptom.
- Search for `ERROR`, `FATAL`, `Exception`, `denied`, `refused`, `timeout`, `Out of memory`.
- Correlate across logs (app, web server, kernel).

### Common mistakes

- Reading the wrong log (app log vs. service journal vs. web server log).
- Not checking timestamps/timezones.
- Not having rotation: unbounded logs fill the disk (see `logrotate`).

> **ServiceNow bridge:** `journalctl -u <svc>` ~ filtering the System Log by source; `tail -f` ~ watching the live log/transaction log while reproducing; `/var/log` ~ the node's log files.

### Quick recall

1. Where do you read the logs of a systemd service?
2. What does `journalctl -f` do?
3. When would you use `dmesg`?

---

## 18. Disk and Storage

### Concepts

- **Disk**: physical/virtual storage device (`/dev/sda`, `/dev/nvme0n1`).
- **Partition**: a section of a disk (`/dev/sda1`).
- **Filesystem**: the structure on a partition that organises files (ext4, xfs).
- **Mount point**: directory where a filesystem is attached to the tree (`/`, `/data`).
- **Inode**: metadata record for a file (owner, permissions, size, block locations). Every file uses one inode. A filesystem can run out of **inodes** even with free space (millions of tiny files).

### Commands

```bash
df -h                  # disk FREE space per mounted filesystem
df -i                  # inode usage
du -sh /var/log        # total size of a directory (summary, human-readable)
du -h --max-depth=1 /var | sort -h     # which subdirectory is big
lsblk                  # block devices, partitions, mount points
mount                  # show mounts
sudo mount /dev/sdb1 /data
sudo umount /data
```

### `df` vs `du`

| | `df` | `du` |
|---|---|---|
| Asks | "How full is each **filesystem**?" | "How much space does this **path** use?" |
| Source | Filesystem metadata | Walks files and adds sizes |
| Use | Detect that disk is full | Find **what** is using it |

They can disagree: a deleted file still held open by a running process continues to consume space (`df` counts it, `du` doesn't). Find with `lsof +L1` or `sudo lsof | grep deleted`; restart the process to free it.

### Practical: "Server is running out of disk space"

```bash
df -h                                   # which filesystem is full? (/ or /var?)
df -i                                   # or are inodes exhausted?
sudo du -h --max-depth=1 / 2>/dev/null | sort -h | tail    # biggest top-level dirs
sudo du -h --max-depth=1 /var | sort -h | tail
sudo find /var/log -type f -size +100M  # huge log files
sudo journalctl --vacuum-size=200M      # shrink journal
```

Typical culprits: unrotated logs, Docker images/volumes (`docker system df`), old build artifacts, core dumps, temp files, deleted-but-open files.

### Common mistakes

- Deleting files with `rm` but the process still holds them open (space not freed).
- Confusing a full disk with a full inode table.
- Mounting without adding to `/etc/fstab` -> mount disappears after reboot.

### Quick recall

1. Difference between `df` and `du`?
2. What is a mount point?
3. How can disk be "full" with free space showing?

---

## 19. Monitoring

### Tools

| Command | Shows |
|---|---|
| `top` / `htop` | Live CPU, memory, per-process usage, load average |
| `uptime` | Uptime and load averages (1, 5, 15 min) |
| `free -h` | Memory and swap |
| `vmstat 1 5` | CPU, memory, swap, I/O snapshots every second |
| `iostat -x 1` | Disk I/O stats (from `sysstat` package) |
| `df -h` | Disk space |
| `ss`, `ps` | Network sockets, processes |

### Load average

`uptime` shows e.g. `load average: 2.10, 1.50, 1.00` = average number of processes **running or waiting** (including waiting on I/O) over 1/5/15 minutes. Compare with the number of CPU cores (`nproc`): load ≈ cores means fully used; load well above cores means queueing.

### `free -h`

Focus on the **available** column, not "free": Linux uses spare RAM as cache, so low "free" is normal. If `available` is tiny and swap is heavily used, memory is under pressure. If memory runs out, the **OOM killer** may terminate a process (check `dmesg`/`journalctl -k`).

### top essentials

- `%CPU` (sum can exceed 100% on multi-core), `%MEM`, `STAT`
- Keys: `P` sort by CPU, `M` sort by memory, `1` per-core view, `k` kill, `q` quit
- Header `wa` = CPU waiting on I/O (high = disk bottleneck); `us/sy` = user/system time

### "Why is this Linux server slow?" workflow

1. `uptime`: is load high relative to `nproc`?
2. `top`: which process is eating CPU/memory? Is `wa` high?
3. `free -h`: is available memory low? Heavy swapping?
4. `df -h`, `df -i`: is the disk full?
5. `iostat -x 1` / `vmstat 1`: is disk I/O saturated?
6. `ss -s`, `ss -tan | wc -l`: too many connections?
7. Logs: `journalctl -p err -b`, `dmesg -T | tail`, app logs.

| Finding | Likely meaning |
|---|---|
| High CPU, low `wa` | CPU-bound process (busy loop, heavy computation) |
| High `wa`, low CPU | Disk/network I/O bottleneck |
| Low available memory + swap activity | Memory pressure; leak or undersized VM |
| High load but low CPU | Many processes blocked on I/O |

### Common mistakes

- Panicking about low "free" memory without checking "available".
- Reading load average without knowing the number of cores.
- Restarting before capturing evidence (`top`, logs).

### Quick recall

1. What do the three load averages mean?
2. Which column of `free -h` matters most?
3. High `wa` in top indicates what?

---

## 20. Text Processing Utilities

### xargs

Builds command lines from stdin: converts a stream of items into arguments.

```bash
find . -name "*.tmp" | xargs rm
find . -name "*.tmp" -print0 | xargs -0 rm        # safe with spaces in names
cat servers.txt | xargs -n 1 ping -c 1             # one item per command
```

### tee

Writes stdin to **both** the screen and a file.

```bash
./deploy.sh | tee deploy.log           # watch and save
./deploy.sh 2>&1 | tee -a deploy.log   # append; include errors
echo "key=value" | sudo tee /etc/app.conf   # write to a root-owned file
```

### awk (field-based processing)

`awk 'pattern {action}' file`; fields are `$1`, `$2`, ... (whitespace-separated), `$0` whole line, `NF` number of fields.

```bash
awk '{print $1}' access.log                   # first column (client IP in nginx logs)
awk -F: '{print $1, $7}' /etc/passwd          # custom delimiter
awk '$9 == 500 {print $0}' access.log         # lines where field 9 is 500
awk '{sum += $1} END {print sum}' numbers.txt # total
```

Top client IPs:

```bash
awk '{print $1}' access.log | sort | uniq -c | sort -nr | head
```

Breakdown: extract IPs -> sort so duplicates are adjacent -> count each -> sort by count descending -> show top 10.

### sed (stream editor, mainly for substitution)

```bash
sed 's/old/new/' file          # replace first match per line
sed 's/old/new/g' file         # replace all matches per line
sed -i 's/8080/9090/g' app.conf     # edit file in place
sed -n '10,20p' file           # print lines 10 to 20
sed '/^#/d' file               # delete comment lines
```

Make a backup first: `sed -i.bak 's/a/b/' file`.

### Summary: the "pipeline toolkit"

| Tool | Think of it as |
|---|---|
| `cut` | Pick columns by delimiter |
| `sort` / `uniq` | Order and count |
| `wc` | Count |
| `tr` | Character-level translate/delete |
| `awk` | Column-aware logic |
| `sed` | Find-and-replace on streams |
| `xargs` | Turn lines into arguments |
| `tee` | Split output to screen + file |

### Common mistakes

- `sed -i` without a backup on important files.
- `xargs rm` with filenames containing spaces (use `-print0`/`-0`).
- `uniq` without `sort`.

### Quick recall

1. What does `awk '{print $1}'` do?
2. When do you need `tee`?
3. Why use `xargs`?

---

## 21. Troubleshooting

### Universal workflow

```text
1. Is the process running?          ps aux | grep, pgrep -a
2. Is the service running?          systemctl status
3. Is the port listening?           ss -tulnp
4. Is the app logging errors?       journalctl -u, tail -f, grep
5. Is networking working?           curl, ping, dig, firewall/security group
6. Are permissions correct?         ls -l, id, namei -l
7. Is disk space available?         df -h, df -i
8. Is CPU/memory exhausted?         top, free -h, dmesg
```

Mindset: **gather evidence before changing things.** Move from broad ("is it up?") to specific ("what does the log say?"). Change one thing at a time.

### Scenario 1: "Permission denied"

Check: `id` -> `ls -l target` + `ls -ld` for parent directories -> `namei -l path` -> which user runs the process -> fix with `chmod`/`chown`/group, not blanket `sudo` or `777`.

### Scenario 2: "Port 8080 isn't responding"

`ss -tulnp | grep 8080` (listening? which process? which bind address?) -> `curl -v localhost:8080` -> `systemctl status` / `journalctl -u` -> firewall (`ufw status`, cloud security group).

### Scenario 3: "Server is running out of disk space"

`df -h` -> `df -i` -> `du -h --max-depth=1` drill-down -> find large files (`find -size +100M`) -> check deleted-but-open files (`lsof +L1`) -> rotate/clean logs, prune Docker.

### Scenario 4: "Java application suddenly stopped"

1. `systemctl status myapp` and `pgrep -a java`: is it gone?
2. `journalctl -u myapp -n 200`: exit reason, stack trace.
3. `dmesg -T | grep -i -E "killed process|out of memory"`: OOM killer?
4. `free -h`, `df -h`: resources?
5. Check app log for `OutOfMemoryError`.
6. Check recent changes (deploy, config, permissions).
7. Restart (`systemctl restart`) only after capturing evidence.

### Scenario 5: "SSH connection isn't working"

Timeout -> network/firewall/security group/VM state. Refused -> `sshd` not running or wrong port. Permission denied -> wrong user/key/permissions. Use `ssh -v`.

### Scenario 6: "CPU usage is extremely high"

1. `uptime` + `nproc`: confirm load vs cores.
2. `top` (press `P`): which PID?
3. `ps -p PID -o pid,ppid,user,etime,cmd`: what is it, who started it, how long?
4. Is it expected (batch job) or runaway? Check app logs and recent deployments.
5. Also check `wa` (maybe it's I/O, not CPU) and for unknown processes (security).
6. Mitigate: `kill PID` (SIGTERM first), restart service, scale, or fix the code.

### Quick recall

1. List the eight-step workflow from memory.
2. Port isn't responding: first two commands?
3. Java app disappeared: what do you check for in `dmesg`?

---

## 22. Linux with Cloud, DevOps and Docker

### Cloud

Cloud VMs (EC2, Azure VMs, GCE) are overwhelmingly Linux. Your day-to-day: SSH in, check services, read logs, manage permissions, install packages, monitor resources. Cloud networking (security groups, VPCs) sits *outside* the VM; Linux firewall and bind addresses sit *inside*: you must check both.

### Docker

```text
Docker
 ↓
Linux processes
 ↓
Namespaces (what a process can see) + cgroups (how much it can use)
 ↓
Container
```

- A container is **not a VM**; it is a normal Linux process (or group) isolated by the kernel.
- **Namespaces** isolate views: process IDs, network, filesystem mounts, hostnames, users.
- **cgroups** limit resources: CPU, memory.
- All containers share the **host's kernel**, which is why Linux knowledge applies directly: `docker exec -it c bash`, environment variables (`-e`), file permissions on volumes, ports (`-p 8080:8080`), logs (`docker logs` ≈ `tail -f`).

### Kubernetes

- **Nodes** are Linux machines; **pods** run containers (Linux processes) on them.
- Debugging uses Linux skills: `kubectl logs` (logs), `kubectl exec -it pod -- sh` (shell in container), env vars and secrets (configuration), pod networking/ports, resource limits (cgroups), OOMKilled (the OOM killer).

### CI/CD

CI/CD runners (GitHub Actions, Jenkins, GitLab) are typically Linux machines/containers executing **shell commands**. Understanding the following prevents most pipeline failures:

- **Shell commands and exit codes**: a non-zero exit status fails the step.
- **Environment variables and secrets**: injected into jobs.
- **Permissions**: `Permission denied` on scripts (`chmod +x`), file ownership in mounted workspaces.
- **Processes**: starting test servers in the background, cleanup.
- **Networking**: pulling dependencies, reaching registries, health checks with `curl`.

### Backend application on Linux

```text
Linux server
    ↓
Java process (managed by systemd)
    ↓
Spring Boot application
    ↓
Port 8080 (listening socket)
    ↓
Database (e.g. PostgreSQL on 5432)
```

Typical setup: app runs as dedicated low-privilege user via a systemd unit, configured with environment variables (`SPRING_PROFILES_ACTIVE`, `DB_URL`), logs to journald or `/var/log/myapp`, optionally behind Nginx on 80/443 reverse-proxying to 8080. When it breaks, you use: `systemctl`, `journalctl`, `ss`, `curl`, `ps`, `df`, `free`.

### Where Linux skills show up in your career path

| Domain | Linux skills used |
|---|---|
| Backend / AI engineering | Running services, env vars, logs, ports, deployment on VMs |
| Cloud | SSH, packages, networking, security groups, monitoring |
| Docker/Kubernetes | Processes, namespaces, logs, shell inside containers |
| CI/CD | Bash, permissions, env vars, exit codes |
| Production support (ITSM background) | Triage workflow, logs, services, resource checks |

> **ServiceNow bridge:** the troubleshooting workflow in section 21 is the same discipline as incident triage: confirm impact, check service health, read the logs, check dependencies (network/disk/CPU), then fix and verify. Linux simply gives you the commands for the infrastructure layer underneath the application.

### Quick recall

1. Is a container a VM? Why or why not?
2. What do namespaces and cgroups do?
3. Why do CI pipelines fail with non-zero exit codes?

---

## 23. Command Cheat Sheet

### Navigation and files

| Command | Purpose | Example |
|---|---|---|
| `pwd` | Current directory | `pwd` |
| `ls` | List files | `ls -lah` |
| `cd` | Change directory | `cd /var/log` |
| `mkdir` | Create directory | `mkdir -p a/b/c` |
| `touch` | Create empty file | `touch file.txt` |
| `cp` | Copy | `cp -r src dst` |
| `mv` | Move/rename | `mv old new` |
| `rm` | Delete | `rm -r dir` |
| `file` | Identify type | `file archive.bin` |
| `stat` | File metadata | `stat file` |

### Viewing and text

| Command | Purpose | Example |
|---|---|---|
| `cat` | Print file | `cat file` |
| `less` | Page through file | `less app.log` |
| `head` / `tail` | First/last lines | `tail -n 50 app.log` |
| `tail -f` | Follow live | `tail -f app.log` |
| `wc` | Count | `wc -l file` |
| `sort` / `uniq` | Order / dedupe | `sort f \| uniq -c` |
| `cut` | Columns | `cut -d: -f1 /etc/passwd` |
| `tr` | Translate chars | `tr a-z A-Z` |
| `awk` | Field processing | `awk '{print $1}' log` |
| `sed` | Substitute | `sed 's/a/b/g' f` |
| `xargs` | Stdin to arguments | `find . -name "*.tmp" \| xargs rm` |
| `tee` | Screen + file | `cmd \| tee out.log` |

### Search

| Command | Purpose | Example |
|---|---|---|
| `find` | Find files | `find . -name "*.log"` |
| `grep` | Search text | `grep -rn "ERROR" /var/log` |
| `which` | Locate command in PATH | `which python3` |
| `locate` | Fast name search | `locate nginx.conf` |

### Users and permissions

| Command | Purpose | Example |
|---|---|---|
| `whoami` / `id` | Identity | `id` |
| `sudo` | Run as root | `sudo systemctl restart nginx` |
| `chmod` | Change mode | `chmod 755 run.sh` |
| `chown` | Change owner | `sudo chown user:grp file` |

### Processes and services

| Command | Purpose | Example |
|---|---|---|
| `ps` | List processes | `ps aux` |
| `top` / `htop` | Live view | `top` |
| `pgrep` | PID by name | `pgrep -a java` |
| `kill` | Signal process | `kill PID` |
| `systemctl` | Manage services | `systemctl status nginx` |
| `journalctl` | systemd logs | `journalctl -u nginx -f` |

### Network and SSH

| Command | Purpose | Example |
|---|---|---|
| `ip addr` | IP addresses | `ip addr` |
| `ping` | Reachability | `ping -c 4 host` |
| `curl` | HTTP request | `curl -v localhost:8080` |
| `ss` | Listening sockets | `ss -tulnp` |
| `dig` | DNS query | `dig example.com` |
| `ssh` | Remote shell | `ssh -i key.pem user@host` |
| `scp` | Remote copy | `scp f user@host:/tmp/` |

### Disk and system

| Command | Purpose | Example |
|---|---|---|
| `df` | Filesystem usage | `df -h` |
| `du` | Directory size | `du -sh dir` |
| `lsblk` | Block devices | `lsblk` |
| `free` | Memory | `free -h` |
| `uptime` | Load/uptime | `uptime` |
| `vmstat` | System stats | `vmstat 1 5` |
| `dmesg` | Kernel messages | `dmesg -T \| tail` |

### Packages and environment

| Command | Purpose | Example |
|---|---|---|
| `apt` | Debian/Ubuntu packages | `sudo apt install nginx` |
| `dnf` / `yum` | RHEL family packages | `sudo dnf install nginx` |
| `export` | Set env var | `export APP_ENV=prod` |
| `env` / `printenv` | Show env | `printenv PATH` |

---

## 24. Common Mistakes

| Mistake | Why it hurts | Fix |
|---|---|---|
| `rm -rf` without checking `pwd` | Irreversible deletion | `pwd`, `ls`, then delete; consider `-i` |
| `chmod 777` to "fix" things | Everyone can modify/execute | Diagnose with `ls -l`, `id`; set minimal permissions |
| Reflexive `kill -9` | Corrupted state, orphans | `kill PID` first |
| `sudo` for everything | Wide blast radius | Fix ownership; sudo only when required |
| `>` instead of `>>` | Overwrites file | Use `>>` to append |
| Unquoted variables/wildcards | Word splitting, premature expansion | Quote: `"$var"`, `"*.log"` |
| `start` without `enable` | Service gone after reboot | `enable --now` |
| `uniq` without `sort` | Duplicates remain | `sort \| uniq` |
| Not checking logs first | Guessing | `journalctl -u`, `tail -f` |
| Confusing `df` with `du` | Wrong diagnosis | `df` = filesystem, `du` = path |
| Setting a var without `export` | Child programs can't see it | `export VAR=value` |
| Editing `/etc` files without a backup | No rollback | `cp file file.bak` first |
| Ignoring the cloud firewall | "Works locally, not remotely" | Check security group + bind address |

---

## 25. Interview Questions

1. What is the difference between Linux and a Linux distribution?
2. What happens when you type a command and press Enter?
3. Difference between user space and kernel space?
4. What is the difference between `/` and `~`?
5. What does `chmod 755` mean? What about `644`?
6. Why do directories need execute permission?
7. What is a PID? What is PPID? What is PID 1?
8. Difference between a process and a service?
9. Difference between `systemctl start` and `enable`?
10. What does `sudo` do, and why avoid running as root?
11. What is PATH and why does "command not found" happen?
12. What is a pipe? Difference between `>` and `|`?
13. What are stdout and stderr? How do you redirect both to one file?
14. Difference between `kill` and `kill -9`? When use each?
15. Difference between `df` and `du`? Why might they disagree?
16. What is SSH? How do key-based logins work?
17. What is a port? How do you see what's listening on 8080?
18. A server is slow. How do you investigate?
19. A service isn't responding. What do you check, in order?
20. How would you find the 10 largest files under `/var`?
21. How does Docker relate to the Linux kernel?
22. What is the OOM killer?
23. What is an inode?
24. Explain load average.
25. How would you find the top IPs hitting an nginx access log?

---

## 26. Practice Tasks

Do these in a sandbox (WSL, a VM, or a cloud free-tier instance). Write the command before running it.

### Filesystem and files
1. Create `~/lab/{logs,scripts,data}`. Create 3 `.log` files in `logs`.
2. Copy the folder `logs` to `logs_backup`; rename one file; delete the backup.
3. Use `stat` and `file` on `/bin/ls`, `/etc/passwd`.

### Searching and text
4. Find all `.log` files under `/var/log` modified in the last day.
5. Put lines `INFO`, `ERROR`, `WARN`, `ERROR` into `app.log`; count lines containing `ERROR`.
6. Show all lines that do **not** contain `INFO`.
7. Print only the usernames from `/etc/passwd`.
8. From a sample `access.log`, print the 5 most frequent IPs.

### Pipes and redirection
9. Run `ls /nonexistent /etc > out.txt 2> err.txt`; predict what each file contains.
10. Save both stdout and stderr of a command in one file two different ways.

### Permissions
11. Create `run.sh`, try executing it, fix the error with `chmod`.
12. Set `secret.txt` so only you can read and write it. Show the numeric mode.
13. Create a directory, remove `x` from it, then try `cd` and `ls`. Observe the difference between `r` and `x`.

### Processes and services
14. Start `sleep 500 &`; find its PID with `pgrep`; terminate it; verify.
15. Install nginx; `status`, `stop`, `start`, `enable`; check port 80 with `ss`.
16. View the last 50 nginx journal lines with `journalctl`.

### Networking, SSH
17. `curl -I https://example.com`; `dig example.com`; `ss -tuln`.
18. Generate an ed25519 key; inspect `~/.ssh` and its permissions.

### Disk and monitoring
19. Find the largest directory under `/var` using `du`.
20. Capture `uptime`, `free -h`, and top 5 CPU processes in one script that writes `report.txt`.

### Scripting
21. Write `check.sh <service>` that prints running/not running and returns the right exit code.
22. Write a script that takes a directory and prints the number of `.log` files in it.

---

## 27. Final Assessment

Attempt every question before looking at the answer key.

### A. Rapid-fire (20)

1. Linux is technically which component?
2. What does a distribution add on top of the kernel?
3. Which directory holds configuration?
4. Which directory holds logs?
5. What does `~` mean?
6. What does `..` mean?
7. Which command shows your current directory?
8. Which flag of `ls` shows hidden files?
9. Which command follows a log file live?
10. Which operator appends stdout to a file?
11. What FD number is stderr?
12. What is UID 0?
13. What does `x` mean on a directory?
14. What number is `rw-`?
15. Which signal does `kill PID` send by default?
16. Which systemctl command makes a service start at boot?
17. Which package manager does Ubuntu use?
18. What is the default SSH port?
19. What does `127.0.0.1` represent?
20. What does `df` report vs `du`?

### B. Predict the output (10)

1. `echo "$USER"` run as user `diya`.
2. `ls -ld /tmp` shows which first character in the mode string?
3. `echo hello > f.txt; echo world >> f.txt; cat f.txt`
4. `echo 'Hi $USER'` vs `echo "Hi $USER"`.
5. `ls /nonexistent; echo $?` (0 or non-zero?)
6. `echo $(( 3 + 4 ))`
7. `chmod 640 f.txt; ls -l f.txt` (mode string?)
8. `printf "b\na\nb\n" | sort | uniq -c`
9. `grep -v "a" <<< $'a\nb\nc'`
10. `ls /etc /nonexistent 2>/dev/null` (what appears on the screen?)

### C. Command-writing (5)

1. Find all `.log` files modified in the last 24 hours under `/var/log`.
2. Show all lines containing `ERROR` (case-insensitive) with line numbers in `app.log`.
3. Show which process is listening on port 8080.
4. Show disk usage of every mounted filesystem in human-readable form.
5. Find the PID(s) of a process called `java`.

### D. Troubleshooting (5)

1. Your script `deploy.sh` prints `Permission denied` when run as `./deploy.sh`. What do you check and do?
2. `curl localhost:8080` gives `Connection refused`. What do you check?
3. `df -h` shows `/` at 100%. How do you find the cause?
4. `systemctl status myapp` shows `failed`. Next steps?
5. After a reboot, nginx isn't running, though it ran yesterday. Why, and what do you do?

### E. Interview (5)

1. Explain what happens when you run `ls`.
2. Why shouldn't you `kill -9` first?
3. How do SSH keys work?
4. A server is slow. Walk through your investigation.
5. How is a Docker container related to Linux processes?

<details>
<summary>Answer key (open only after attempting)</summary>

**A. Rapid-fire**
1. The kernel.
2. Tools (GNU), package manager, init system, config, repositories.
3. `/etc`
4. `/var/log`
5. Your home directory.
6. Parent directory.
7. `pwd`
8. `-a`
9. `tail -f`
10. `>>`
11. 2
12. root (superuser)
13. Permission to enter/traverse the directory.
14. 6
15. SIGTERM (15)
16. `systemctl enable`
17. `apt`
18. 22
19. localhost/loopback: this machine itself.
20. `df`: space per filesystem; `du`: space used by files/directories at a path.

**B. Predict**
1. `diya`
2. `d` (and `/tmp` usually ends with `t`: `drwxrwxrwt`, the sticky bit)
3. `hello` then `world`
4. `Hi $USER` vs `Hi diya`
5. Error message (stderr) and `2` (non-zero)
6. `7`
7. `-rw-r-----`
8. `1 a` and `2 b`
9. `b` and `c`
10. Only the contents of `/etc` (errors hidden)

**C. Commands**
1. `find /var/log -type f -name "*.log" -mtime -1`
2. `grep -in "ERROR" app.log`
3. `sudo ss -tulnp | grep 8080` (or `sudo lsof -i :8080`)
4. `df -h`
5. `pgrep java` (or `pidof java`)

**D. Troubleshooting**
1. `ls -l deploy.sh` -> missing `x` -> `chmod +x deploy.sh`; also check shebang and the directory's `x` bit if needed.
2. Is the process running (`ps`/`pgrep`)? Service status? `ss -tulnp | grep 8080` (is anything listening?). Check logs (`journalctl -u`). Check the port number and bind address.
3. `df -h` -> which filesystem; `df -i`; `du -h --max-depth=1` drill-down; large files with `find -size`; check logs, Docker, deleted-open files (`lsof +L1`).
4. `journalctl -u myapp -n 100` for the error; check config, permissions, port conflicts (`ss -tulnp`), resources (`df`, `free`); fix, then `restart`.
5. It was `start`ed but not `enable`d. `sudo systemctl enable --now nginx`.

**E. Interview**
1. Shell parses command, searches PATH, asks the kernel to fork/exec a new process, program makes system calls, output goes to stdout, process exits with a status.
2. SIGTERM allows graceful cleanup; SIGKILL cannot be handled and may corrupt data or leave locks/orphans. Use `kill -9` only if the process ignores SIGTERM.
3. Key pair: private stays on your machine; public key is in the server's `authorized_keys`. Server issues a challenge only the private key can answer; the private key is never transmitted.
4. `uptime`/`top` (CPU, load vs cores, `wa`), `free -h` (memory/swap), `df -h` (disk), `iostat`/`vmstat` (I/O), `ss` (connections), logs/`dmesg`.
5. A container is an isolated Linux process using namespaces (isolation) and cgroups (resource limits), sharing the host kernel.

</details>

---

## 28. Final Revision Checklist and Next Steps

### Linux questions I should be able to answer

- What is the difference between Linux and a Linux distribution?
- What happens when you run a command?
- What is the difference between `/` and `~`?
- What does `chmod 755` mean?
- Why do directories need execute permission?
- What is a PID?
- Difference between process and service?
- Difference between `systemctl start` and `enable`?
- What does `sudo` do?
- What is PATH?
- What is a pipe?
- What is stdout/stderr?
- What is SSH?
- What is a port?
- Difference between `df` and `du`?
- How would you troubleshoot a server with high CPU?
- How would you troubleshoot a service that isn't responding?

### Revision checklist

Tick each when you can do it without notes.

**Fundamentals**
- [ ] Explain kernel vs distro, shell vs terminal
- [ ] Describe the lifecycle of a command (shell -> fork/exec -> syscalls -> kernel)
- [ ] Name the purpose of `/etc`, `/var`, `/home`, `/tmp`, `/proc`, `/usr`, `/opt`, `/dev`

**Files and search**
- [ ] Navigate with absolute and relative paths
- [ ] Create/copy/move/rename/delete safely
- [ ] Use `find` with `-type`, `-name`, `-mtime`, `-size`
- [ ] Use `grep` with `-i -r -n -v -E`
- [ ] Use `tail -f`, `less`, `head`, `wc`, `sort | uniq -c`

**Shell**
- [ ] Redirect stdout/stderr (`>`, `>>`, `2>`, `&>`, `2>&1`)
- [ ] Build pipelines
- [ ] Quote correctly; use `$(...)` and `$?`
- [ ] Write a script with args, `if`, `for`, function

**Access control**
- [ ] Read `-rwxr-xr--` and numeric modes
- [ ] Use `chmod` (symbolic and numeric), `chown`, `chgrp`
- [ ] Explain directory `x` and least privilege

**Operations**
- [ ] List and stop processes (`ps`, `pgrep`, `kill`)
- [ ] Manage services (`status/start/stop/restart/enable`)
- [ ] Read logs (`journalctl -u`, `-f`, `/var/log`, `dmesg`)
- [ ] Install packages with `apt`/`dnf`
- [ ] Set and persist environment variables and PATH

**Network and remote**
- [ ] Use `ip`, `ping`, `curl`, `ss`, `dig`
- [ ] Explain ports, localhost, DNS, bind addresses
- [ ] Set up and debug SSH key access; know key file permissions

**Diagnostics**
- [ ] `df` vs `du`; find what fills a disk
- [ ] Interpret `top`, `free -h`, `uptime` load
- [ ] Walk through the 8-step troubleshooting workflow
- [ ] Explain Docker as namespaces + cgroups on the Linux kernel

### Self-assessment template

After attempting the final assessment, categorise each topic:

| Topic | Status |
|---|---|
| Fundamentals/architecture | 🟢 / 🟡 / 🔴 |
| Filesystem | |
| Navigation/file ops | |
| Searching | |
| Pipes/redirection | |
| Users/groups | |
| Permissions | |
| Processes | |
| systemd services | |
| Packages | |
| Env vars | |
| Bash scripting | |
| Networking | |
| SSH | |
| Logs/troubleshooting | |
| Disk | |
| Monitoring | |
| Text utilities | |
| Linux + Docker/cloud | |

🟢 strong, 🟡 understand but need practice, 🔴 need to relearn.

### What to learn next

Suggested order, adjusted by your self-assessment:

1. **Git**: if not yet comfortable with branches, merges, rebasing and remotes. Needed for every repository and pipeline.
2. **Bash scripting practice**: if the script questions were weak; automation is where Linux compounds.
3. **Networking** (DNS, HTTP, TCP, load balancers, TLS): if the port/SSH/curl questions were weak.
4. **Docker**: build on section 22; write a Dockerfile, run containers with ports, volumes and env vars.
5. **Cloud (AWS/GCP/Azure)**: deploy a backend on a Linux VM, then move to managed services.
6. **CI/CD and DevOps tooling**: GitHub Actions, then Kubernetes basics.
7. **Backend/AI project deployment**: put a project on a VM with systemd + Nginx, with logs and monitoring, as a portfolio piece.

**Recommended path for your goals (AI Engineering and production roles):** Linux -> Git -> Docker -> cloud VM deployment of a real project -> CI/CD. Deploying one of your own applications to a Linux server end-to-end is the best single exercise to cement everything above.