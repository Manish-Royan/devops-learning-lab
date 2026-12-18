# 🐳 Docker Learning Journey: Crafting a Container From Scratch

> **Goal:** Assemble a container by hand — jail a filesystem with `chroot`, isolate it with `unshare` namespaces, and leash its appetite with `cgroups` — using only raw Linux commands inside a disposable Fedora container. This is the bridge between the Linux kernel foundation and every Docker command that follows.

> 🔗 **Foundation chapters:** The kernel-level deep dive for this topic lives in [`../../linux/16-linux-container-from-scratch/`](../../linux/16-linux-container-from-scratch/) — `1-chroot.md`, `2-namespaces.md`, and `3-hands-on-linux-container.md`. This chapter runs the same lab from the Docker track and adds the reasoning for why each step exists.

---

## 📍 The Recipe

A container is not one feature. It is three Linux kernel features assembled together:

```mermaid
flowchart TD
    A["Container"] --> B["1. chroot<br>jail the filesystem"]
    A --> C["2. Namespaces<br>isolate processes, network, hostname"]
    A --> D["3. Cgroups<br>limit CPU, memory, process count"]

    E["Docker automates<br>all three on every run"] -.-> A

    style A fill:#4ecdc4,color:#fff
    style B fill:#bbdefb
    style C fill:#c8e6c9
    style D fill:#fff9c4
    style E fill:#f9a825,color:#000
```

Jail a process, isolate its view, leash its resources — the result is a handcrafted container. Docker performs these same steps on every `docker run`.

---

## 1️⃣ The Multi-Tenant Problem

A server rented to customers running untrusted code. Three tenants:

```mermaid
flowchart TD
    A["Shared Linux Server"] --> B["Alice<br>e-commerce<br>good citizen"]
    A --> C["Bob<br>e-commerce<br>good citizen"]
    A --> D["Eve<br>ulterior motives<br>steal money, source code,<br>disrupt competitors"]

    E["If all three get<br>unfettered root access..."] -.-> D
    D --> F["Eve reads their files,<br>kills their processes,<br>destroys their business"]

    style A fill:#ffe0b2
    style D fill:#ffcdd2
    style F fill:#ff6b6b,color:#fff
```

Three problems, three solutions:

| Problem | Eve can... | Solution |
|---|---|---|
| **File theft** | Read Alice's and Bob's files | `chroot` — jail each tenant's filesystem |
| **Process attacks** | See and kill other tenants' processes (`ps aux` → `kill -9`) | Namespaces — hide each tenant's process tree |
| **Resource starvation** | Consume all CPU and RAM on Black Friday, crashing everyone else | Cgroups — limit each tenant's resource usage |

Each solution in sequence, each closing the gap the previous one left open.

---

## 2️⃣ Lab Setup: A Disposable Fedora Container

The lab runs inside a throwaway container so the host stays clean. Delete the container and everything disappears.

```bash
manishbishwakarma@fedora:~$ docker run -it --name chroot-lab --rm --privileged fedora:latest bash
```

| Flag | Why it is here |
|---|---|
| `-it` | Interactive shell — type commands directly |
| `--name chroot-lab` | Fixed name (without it, Docker assigns a random one) |
| `--rm` | Delete the container on exit — nothing persists |
| **`--privileged`** | Grants the container full kernel access. `chroot` requires the `CAP_SYS_CHROOT` capability, which default containers do not have |
| `fedora:latest` | Fedora base image — matches the host distro |

Verify the environment:

```bash
[root@3903aa4f3f5d /]# cat /etc/os-release
Fedora release 45 (Forty Five)
```

`cat` reads a file and prints it. `/etc/os-release` identifies the distribution and version — it works on nearly every Linux distro.

> 🧭 **Why run the lab inside Docker?** A disposable container gives a clean Linux environment that resets on exit. No host pollution, no cleanup burden. This pattern — experiment inside a throwaway container — is a DevOps habit worth building early.

---

## 3️⃣ Step 1: chroot — Jail the Filesystem

### 📝 The Failing First Attempt

```bash
# Create the jail and put a secret inside it
[root@3903aa4f3f5d /]# mkdir -p my-new-root
[root@3903aa4f3f5d /]# echo "super secret thing" > my-new-root/secret.txt

# Attempt chroot
[root@3903aa4f3f5d /]# chroot /my-new-root/ bash
chroot: failed to run command 'bash': No such file or directory
```

### 🎯 Why It Fails

```mermaid
flowchart TD
    A["chroot /my-new-root bash"] --> B["Kernel: root is now /my-new-root"]
    B --> C["Process can ONLY see inside the jail"]
    C --> D["Try to run bash"]
    D --> E{"bash exists inside<br>the jail?"}
    E -->|"No — folder is empty"| F["❌ No such file or directory"]

    G["The real /bin/bash on the host<br>is invisible from inside the jail"] -.-> D

    style F fill:#ffcdd2
    style E fill:#fff9c4
```

The error message is misleading. `bash` exists at `/bin/bash` on the host — but from inside the jail, `/bin/bash` does not exist. The process cannot see outside its new root, and an empty jail contains nothing.

### 📝 Copy the Binary and Its Libraries

Binaries depend on **shared libraries** (the Linux equivalent of Windows DLLs). Use `ldd` to list them:

```bash
[root@3903aa4f3f5d /]# mkdir -p my-new-root/bin my-new-root/lib64
[root@3903aa4f3f5d /]# cp /bin/bash my-new-root/bin/
[root@3903aa4f3f5d /]# ldd /bin/bash
	linux-vdso.so.1 (0x00007f7d4946d000)
	libtinfo.so.6 => /lib64/libtinfo.so.6 (0x00007f7d492b5000)
	libc.so.6 => /lib64/libc.so.6 (0x00007f7d490b7000)
	/lib64/ld-linux-x86-64.so.2 (0x00007f7d4946f000)

# Copy the libraries (ignore lines without paths)
[root@3903aa4f3f5d /]# cp /lib64/libtinfo.so.6 /lib64/libc.so.6 /lib64/ld-linux-x86-64.so.2 my-new-root/lib64/

# Retry chroot
[root@3903aa4f3f5d /]# chroot /my-new-root /bin/bash
bash-5.3# ls
bash: ls: command not found
```

Bash works now — but `ls` fails. Every binary needs the same treatment. Copy `ls`, check `ldd /bin/ls`, copy its libraries (`libselinux.so.1`, `libcap.so.2`, `libpcre2-8.so.0`, `libgcc_s.so.1`), and retry.

### 📝 The cat Exercise

The lab leaves one binary as an exercise: make `cat` work so the secret file is readable from inside the jail.

```bash
[root@3903aa4f3f5d /]# cp /bin/cat my-new-root/bin/
[root@3903aa4f3f5d /]# ldd /bin/cat
	linux-vdso.so.1 (0x00007fda9acaa000)
	libc.so.6 => /lib64/libc.so.6 (0x00007fda9aa97000)
	/lib64/ld-linux-x86-64.so.2 (0x00007fda9acac000)
# libc and ld-linux are already copied — cat needs no new libraries

[root@3903aa4f3f5d /]# chroot /my-new-root /bin/bash
bash-5.3# pwd
/
bash-5.3# ls
bin  lib64  secret.txt
bash-5.3# cat secret.txt
super secret thing
```

The jail now contains `bin`, `lib64`, and `secret.txt` — and nothing else. `pwd` reports `/` because for this process, the jail **is** the root. Exit with `Ctrl+D` or `exit`.

> 🧭 **Fedora vs Ubuntu paths:** Fedora keeps 64-bit libraries in `/lib64/`. Ubuntu/Debian keeps them in `/lib/x86_64-linux-gnu/`. Run `ldd` on your own system and copy from the paths it prints.

> 🧭 **Faster alternative:** Manual copying teaches the mechanism. Tools build a complete mini-OS in one step — `debootstrap` on Debian/Ubuntu (~150 MB, downloads every run, no caching) and `dnf --installroot` on Fedora (used in the namespaces chapter of this series).

---

## 4️⃣ The Gap: Process Visibility

The jail locks the filesystem. It does not lock anything else.

Start a background process in a second terminal attached to the same container (`docker exec -it chroot-lab bash`), then check process visibility:

```bash
# Terminal 2 (inside the container, outside the chroot):
[root@3903aa4f3f5d /]# tail -f /my-new-root/secret.txt &

# Inside the chroot (terminal 1) — after copying ps via procps-ng:
bash-5.3# ps aux
USER   PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root     1  0.0  0.0   5008  4232 pts/0    Ss+  10:32   0:00 bash
root    110  0.0  0.0   3100  2028 pts/0    S    12:26   0:00 tail -f /my-new-root/secret.txt

# Kill the external process from inside the jail:
bash-5.3# kill -9 110
```

The chrooted process **killed a process outside its jail**. `chroot` changed where the filesystem starts; it changed nothing about process visibility. A jailed tenant can still see, kill, and hijack every other process on the machine.

> 🧭 **The security lesson:** chroot alone protects files. It does not protect processes, memory, or CPU. This gap is the reason namespaces exist.

---

## 5️⃣ Step 2: Namespaces — `unshare`

Namespaces hide processes (and network, mounts, hostname) from other processes. The `unshare` command creates a new namespace set and runs a command inside it.

### 📝 Build a Complete Root Filesystem First

The namespace needs a real Linux filesystem to run against. Two tools:

**Fedora (dnf --installroot):**

```bash
[root@ef21debc66c9 /]# mkdir -p /better-root
[root@ef21debc66c9 /]# dnf --installroot=/better-root --releasever=45 --use-host-config install -y \
    fedora-release bash coreutils procps-ng util-linux
```

**Ubuntu (debootstrap):**

```bash
root@ubuntu:~# apt-get update -y
root@ubuntu:~# apt-get install debootstrap -y
root@ubuntu:~# debootstrap --variant=minbase jammy /better-root
```

| | Fedora (`dnf --installroot`) | Ubuntu (`debootstrap`) |
|---|---|---|
| Downloads | ~41 MB, 73 packages | ~150 MB |
| Caching | Cached by dnf | Downloads every run |
| Gotcha | Requires `--use-host-config` or it fails with "No repositories were loaded from the installroot" | `--variant=minbase` keeps it small |

### 📝 Enter the Namespaced Environment

```bash
[root@ef21debc66c9 /]# unshare --mount --uts --ipc --net --pid --fork --user --map-root-user chroot /better-root bash

# Mount the virtual filesystems so tools work inside
bash-5.3# mount -t proc none /proc
bash-5.3# mount -t sysfs none /sys
bash-5.3# mount -t tmpfs none /tmp
```

### 📊 Flag Breakdown

```mermaid
flowchart LR
    A["unshare"] --> B["--mount"]
    A --> C["--uts"]
    A --> D["--ipc"]
    A --> E["--net"]
    A --> F["--pid"]
    A --> G["--fork"]
    A --> H["--user"]
    A --> I["--map-root-user"]

    B --> B1["New mount table"]
    C --> C1["New hostname space"]
    D --> D1["Isolated IPC<br>(shared memory, semaphores)"]
    E --> E1["New network stack"]
    F --> F1["New process tree<br>(bash becomes PID 1)"]
    G --> G1["Run bash as the first<br>process in the new namespaces"]
    H --> H1["New user ID mapping"]
    I --> I1["Map root inside<br>to unprivileged outside"]

    style A fill:#4ecdc4,color:#fff
    style F1 fill:#ff6b6b,color:#fff
```

### 📝 Verify Process Isolation

```bash
bash-5.3# ps aux
USER   PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root     1  0.0  0.0   5032  4392 ?        S    22:57   0:00 bash
root     5  0.0  0.0   6224  3988 ?        R+   22:59   0:00 ps aux
```

Two processes. The host's 312 processes — systemd, sshd, dockerd — are invisible. From terminal #2 (outside), find the external `tail` PID and attempt the kill:

```bash
bash-5.3# kill -9 <external tail PID>
kill: (PID): No such process
```

The kill fails. The process exists on the host, but from inside the namespace it does not exist — the PID number refers to a different namespace. Process attacks are now impossible.

Two more isolation proofs from the lab:

```bash
bash-5.3# hostname
bash: hostname: command not found
# The binary was not installed in /better-root — every command needs to exist inside

bash-5.3# ls -d /better-root
ls: cannot access '/better-root': No such file or directory
# /better-root is the root now — it IS /, so /better-root does not exist inside
```

> 🧭 **The chroot comparison:** chroot changed where the filesystem starts. `unshare` changes the filesystem, the process tree, the network, the hostname, and the user identity — at once. That is the jump from "jailed process" to "container."

---

## 6️⃣ Step 3: Cgroups — Limit the Resources

Isolation is complete. Resources are not. The unshared environment can still consume every byte of RAM and pin every CPU core. On the biggest shopping day of the year, one tenant runs a memory-hungry script and every other tenant goes down.

**Cgroups** (control groups) fix this. Invented at Google — an infinite-loop bug in Maps should not take down Gmail. Cgroups assign processes to groups and enforce per-group limits: CPU, memory, disk I/O, process count.

### 📝 Check Your Cgroup Version

```bash
manishbishwakarma@fedora:~$ grep -c cgroup /proc/mounts
```

Output `0` or `1` → cgroups v2 (the standard). More than 1 → cgroups v1 (deprecated).

### 📝 The Pseudo-Filesystem Interface

Cgroups expose configuration through files in `/sys/fs/cgroup/` — write values to files to set limits:

```bash
[root@ef21debc66c9 /]# cd /sys/fs/cgroup

# Create a cgroup by making a directory — the kernel populates it with config files
[root@ef21debc66c9 cgroup]# mkdir sandbox
```

### 📝 Move the Unshared Environment into the Cgroup

Find the unshared bash PID (the bash process immediately after `unshare`):

```bash
[root@ef21debc66c9 /]# ps aux | grep unshare
root   1717  ... unshare --mount --uts --ipc --net --pid --fork --user --map-root-user chroot /better-root bash

[root@ef21debc66c9 /]# echo 1717 > /sys/fs/cgroup/sandbox/cgroup.procs
[root@ef21debc66c9 /]# cat /sys/fs/cgroup/sandbox/cgroup.procs
1717
```

A process belongs to **exactly one** cgroup. Moving it to `sandbox` automatically removes it from the root cgroup — no manual cleanup.

### 📝 Enable Controllers for the Sandbox

New cgroups have no controllers enabled. Controllers are enabled on the parent and inherited by children — but the parent cgroup currently holds processes, and **a cgroup with processes cannot have its `subtree_control` modified**.

```mermaid
flowchart TD
    A["Problem: sandbox has no controllers"] --> B["Parent (root) holds them all<br>in cgroup.controllers"]
    B --> C["But cgroup.subtree_control is empty<br>→ children inherit nothing"]
    C --> D{"Can we just echo controllers<br>into subtree_control?"}
    D -->|"No — root cgroup still<br>has processes in it"| E["Fix: move ALL root processes<br>to a new cgroup first"]
    E --> F["mkdir other-procs"]
    F --> G["echo each PID into<br>other-procs/cgroup.procs<br>(one at a time)"]
    G --> H["Now root cgroup is empty"]
    H --> I["Enable controllers:<br>echo +cpuset +cpu +io +memory<br>+hugetlb +pids +rdma > subtree_control"]
    I --> J["✅ sandbox now has all controllers"]

    style A fill:#ff6b6b,color:#fff
    style E fill:#fff9c4
    style J fill:#81c784,color:#000
```

```bash
# Create a holding cgroup for the root's processes
[root@ef21debc66c9 cgroup]# mkdir /sys/fs/cgroup/other-procs

# List the processes to move
[root@ef21debc66c9 cgroup]# cat /sys/fs/cgroup/cgroup.procs
1
1718
1771
1805

# Move them one at a time (a parent may pull children with it — recheck the list each time)
[root@ef21debc66c9 cgroup]# echo 1 > /sys/fs/cgroup/other-procs/cgroup.procs
[root@ef21debc66c9 cgroup]# echo 1718 > /sys/fs/cgroup/other-procs/cgroup.procs
[root@ef21debc66c9 cgroup]# echo 1771 > /sys/fs/cgroup/other-procs/cgroup.procs

# Verify the root is empty
[root@ef21debc66c9 cgroup]# cat /sys/fs/cgroup/cgroup.procs

# Enable all controllers for child cgroups
[root@ef21debc66c9 cgroup]# echo "+cpuset +cpu +io +memory +hugetlb +pids +rdma" > /sys/fs/cgroup/cgroup.subtree_control

# Verify sandbox now has controllers
[root@ef21debc66c9 cgroup]# cat /sys/fs/cgroup/sandbox/cgroup.controllers
cpuset cpu io memory hugetlb pids rdma
```

### 📝 Experiment 1: Memory Limit

```bash
# Check the current limit (max = unlimited)
[root@ef21debc66c9 cgroup]# cat /sys/fs/cgroup/sandbox/memory.max
max

# Set 80 MB (the value is in bytes: 80 × 1024 × 1024 = 83886080)
[root@ef21debc66c9 cgroup]# echo 83886080 > /sys/fs/cgroup/sandbox/memory.max
```

Then run a 1 GB memory consumer from inside the sandboxed environment:

```bash
bash-5.3# yes | tr \\n x | head -c 1048576000 | grep n
```

The pipeline attempts to allocate 1 GB. The cgroup caps it at 80 MB. Inspect the events file to see kernel enforcement counters:

```bash
[root@ef21debc66c9 cgroup]# cat /sys/fs/cgroup/sandbox/memory.events
low 0
high 0
max 0
oom 0
oom_kill 0
oom_group_kill 0
sock_throttled 0
```

The `memory.events` file tracks enforcement counters — `oom_kill` increments each time the kernel kills a process for exceeding `memory.max`.

### 📝 Experiment 2: CPU Limit

```bash
# From outside the sandbox — give the cgroup 5% of one core
# Format: 'quota period' in microseconds → 5000μs of work per 100000μs window
[root@ef21debc66c9 cgroup]# echo '5000 100000' > /sys/fs/cgroup/sandbox/cpu.max

# From inside — pin a core at 100%
bash-5.3# yes > /dev/null
```

Without the limit, `yes` pegs one core at 100%. With `cpu.max` at 5%, `htop` shows the same process consuming a fraction of a core. No configuration change inside the sandbox can override it.

### 📝 Experiment 3: Fork Bomb Prevention

A **fork bomb** is a script that forks itself recursively until all resources are consumed:

```bash
:(){ :|:& };:
```

`:` is the function name. The function calls itself twice in the background, doubling forever. CPU and RAM limits cap the blast radius, but spawning and killing thousands of processes still taxes the kernel. `pids.max` closes that door:

```bash
# Check current process count and limit
[root@ef21debc66c9 cgroup]# cat /sys/fs/cgroup/sandbox/pids.current
1
[root@ef21debc66c9 cgroup]# cat /sys/fs/cgroup/sandbox/pids.max
max

# Cap the sandbox at 3 processes
[root@ef21debc66c9 cgroup]# echo 3 > /sys/fs/cgroup/sandbox/pids.max
```

Run the fork bomb inside the sandbox — it spawns processes until it hits the 3-process ceiling, then every fork fails. The attack dies inside the cage it was launched from.

> ⚠️ **Do not run a fork bomb on a host machine.** Run it only inside the limited cgroup.

---

## 7️⃣ The Complete Container

Three features assembled:

```mermaid
flowchart TD
    A["Container = 3 kernel features"] --> B["chroot<br>filesystem jail"]
    A --> C["namespaces<br>process / network / mount /<br>hostname / IPC / user isolation"]
    A --> D["cgroups<br>memory.max, cpu.max,<br>pids.max"]

    B --> E["Eve cannot read<br>Alice's or Bob's files"]
    C --> F["Eve cannot see or kill<br>their processes"]
    D --> G["Eve cannot starve<br>their CPU or memory"]

    B & C & D --> H["✅ A handcrafted container"]

    style A fill:#4ecdc4,color:#fff
    style H fill:#81c784,color:#000
```

Alice, Bob, and Eve run whatever code they want on the same machine. The only person any of them can interfere with is themselves.

---

## 8️⃣ What Docker Automates

Every `docker run` performs the steps from this lab:

| Manual step (this lab) | Docker equivalent |
|---|---|
| `chroot /better-root bash` | `pivot_root` into the image's filesystem (overlayfs layers) |
| `unshare --mount --uts --ipc --net --pid --fork --user --map-root-user` | Creates all namespaces per container |
| `mount -t proc none /proc` | Mounts /proc, /sys, /dev inside the container |
| `ip link add ... type veth` + IP assignment + bridge | Wires the container into the `docker0` bridge network |
| `mkdir sandbox` + `cgroup.procs` + `memory.max` + `cpu.max` + `pids.max` | Applies `--memory`, `--cpus`, `--pids-limit` flags |
| Copying binaries and libraries by hand | Image layers — dependencies shipped inside the image |
| Manual PID tracking | `docker exec` uses `setns()` to join the running namespace |

Docker adds more on top — image layering, registries, port mapping, volumes — but the isolation core is exactly these three features. Nothing in this lab is optional trivia; it is what happens on every container start.

---

## 9️⃣ Going Deeper

The kernel-level deep dive for this material — including the full namespace type reference, the `/proc/<pid>/ns/` inspection, and the veth-pair networking lab — lives in the Linux foundation chapter:

🔗 [`../../linux/16-linux-container-from-scratch/`](../../linux/16-linux-container-from-scratch/)

| Chapter | Content |
|---|---|
| `1-chroot.md` | chroot mechanics, the root user, capabilities, why chroot is not a security boundary against root |
| `2-namespaces.md` | All 8 namespace types, the three syscalls (`clone`/`unshare`/`setns`), pen-sketch diagrams, Docker flag translations |
| `3-hands-on-linux-container.md` | The full from-scratch lab: unshare, veth networking, tmpfs, container-to-host connectivity debugging |

---

## 🧾 Summary

| Concept | One-line takeaway |
|---|---|
| **Container recipe** | chroot (filesystem) + namespaces (isolation) + cgroups (limits). Three kernel features, assembled. |
| **Multi-tenant risk: files** | Eve reads Alice's files on a shared server → solved by chroot. |
| **Multi-tenant risk: processes** | Eve sees and kills processes across chroot jails (`ps aux` → `kill -9`) → solved by namespaces. |
| **Multi-tenant risk: resources** | Eve consumes all RAM and CPU → solved by cgroups. |
| **`docker run --privileged`** | Grants full kernel capabilities — required here because chroot needs `CAP_SYS_CHROOT`. |
| **`--rm`** | Deletes the container and its filesystem on exit — a disposable lab. |
| **chroot failure mode** | `chroot` into an empty folder fails — bash and its libraries must exist inside the jail. |
| **`ldd /bin/bash`** | Lists the shared libraries a binary requires — copy each into the jail's `lib`/`lib64`. |
| **Fedora lib path** | `/lib64/` (Ubuntu uses `/lib/x86_64-linux-gnu/`). |
| **cat exercise** | `cat` needs only `libc.so.6` + `ld-linux` — already copied for bash, so no new libraries. |
| **`pwd` inside chroot** | Reports `/` — the jail is the entire visible world for that process. |
| **chroot gap** | Filesystem-only isolation. Processes, network, hostname, resources remain shared. |
| **`kill -9` across jails** | A chrooted process can kill host processes — proof that chroot alone is insufficient. |
| **`unshare` flags** | `--mount --uts --ipc --net --pid --fork --user --map-root-user` — one namespace per flag. |
| **`--fork`** | Runs the command as PID 1 in the new namespaces. |
| **`--user --map-root-user`** | Maps root inside the namespace to an unprivileged user on the host. |
| **`mount -t proc none /proc`** | Remounts /proc in the new PID namespace — without it, `ps` shows host processes. |
| **`dnf --installroot`** | Builds a Fedora root filesystem into a directory. Fedora's answer to `debootstrap`. |
| **`--use-host-config`** | Required for `dnf --installroot` to find repositories. |
| **`debootstrap`** | Debian/Ubuntu tool — ~150 MB, downloads every run, no caching. |
| **Post-unshare `ps`** | Shows only bash (PID 1) and ps — full process isolation confirmed. |
| **Post-unshare `kill`** | Killing a host PID fails — the PID does not exist in this namespace. |
| **`ls /better-root` fails** | Correct behavior — inside the chroot, `/better-root` IS `/`, so the path no longer exists. |
| **Cgroups v2 check** | `grep -c cgroup /proc/mounts` → 0 or 1 means v2; more than 1 means v1. |
| **Cgroup interface** | Pseudo-filesystem at `/sys/fs/cgroup/` — read and write config files. |
| **Create a cgroup** | `mkdir /sys/fs/cgroup/sandbox` — the kernel populates it with config files. |
| **Move a process** | `echo <PID> > /sys/fs/cgroup/sandbox/cgroup.procs`. |
| **One cgroup per process** | Moving a process to a new cgroup auto-removes it from the old one. |
| **`cgroup.subtree_control`** | Enables controllers for child cgroups. Cannot be modified while the cgroup holds processes. |
| **Controller enable** | `echo "+cpuset +cpu +io +memory +hugetlb +pids +rdma" > subtree_control` — requires moving root's processes to another cgroup first. |
| **Memory limit** | `echo 83886080 > memory.max` — 80 MB in bytes. |
| **Memory verification** | `cat memory.events` — `oom_kill` increments on each kill over the limit. |
| **CPU limit** | `echo '5000 100000' > cpu.max` — 5000μs of work per 100000μs period = 5% of one core. |
| **PIDs limit** | `echo 3 > pids.max` — caps concurrent processes. |
| **Fork bomb** | `:(){ :|:& };:` — recursive self-forking. Prevented by `pids.max`. |
| **Fork bomb blast radius** | Spawns ~100 processes, then fails on fork — the cage contains the attack. |
| **The complete container** | chroot + namespaces + cgroups. Handcrafted, functional, identical in principle to what Docker produces. |
| **Docker's role** | Automates all three features plus networking, image layering, and registries. |
| **Foundation link** | Full kernel deep dive: `../../linux/16-linux-container-from-scratch/` |
| **DevOps relevance** | Container debugging starts here — filesystem visibility, process visibility, resource limits map directly to `docker exec`, `docker top`, and `--memory`/`--cpus` flags. |
