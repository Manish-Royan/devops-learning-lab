# 3. Building a Linux Container From Scratch

> **Goal:** Demystify containers by building one from scratch — no Docker, no Kubernetes, just raw Linux kernel features. Understand the three primitives that make containers possible (chroot, namespaces, cgroups), then use `unshare` to create isolated PID/UTS/net/mount namespaces, wire up virtual networking with veth pairs, mount a tmpfs filesystem, and debug container-to-host connectivity.

---

## 📍 What This Project Proves

Most DevOps engineers use Docker daily without understanding what it actually *does*. **Docker doesn't create containers — Linux does.** Docker just automates the creation of kernel features that have existed for decades.

```mermaid
flowchart LR
    A["🐳 Docker / 🚢 Kubernetes"] -->|"automates"| B["🔧 Linux Kernel Features"]
    B --> C["Namespaces<br/>(isolation)"]
    B --> D["Cgroups<br/>(resource limits)"]
    B --> E["chroot / pivot_root<br/>(filesystem)"]

    F["You (this project)"] -->|"do manually"| C
    F -->|"do manually"| E

    style A fill:#4ecdc4,color:#fff
    style B fill:#f9a825,color:#000
    style F fill:#bbdefb
```

This project builds a container **manually** using only Linux commands: `unshare`, `ip link`, `mount` and `curl`. By the end, the steps behind `docker run` are clear.

> 🧭 **The DevOps insight:** Containers are not virtual machines. A VM virtualizes hardware (CPU, RAM, disk). A container is just a **normal Linux process** with extra isolation applied by the kernel. The same kernel runs all containers — they share it, but they can't see each other.

---

## 1️⃣ The Three Building Blocks of Containers

Before typing any commands, the three kernel features that make containers possible need to be understood. Docker and Kubernetes orchestrate them rather than inventing them.

### 📊 The Container Trinity

```mermaid
flowchart TD
    A["📦 What is a container?"] --> B["A normal Linux process<br/>with 3 isolation layers"]

    B --> C["1. chroot / pivot_root<br/>Filesystem isolation"]
    B --> D["2. Namespaces<br/>System resource isolation"]
    B --> E["3. Cgroups<br/>Resource limits"]

    C --> C1["What the process can SEE<br/>(filesystem view)"]
    D --> D1["What the process can ACCESS<br/>(PID, net, mount, hostname)"]
    E --> E1["How MUCH the process can use<br/>(CPU, memory, I/O)"]

    style A fill:#4ecdc4,color:#fff
    style C fill:#bbdefb
    style D fill:#c8e6c9
    style E fill:#fff9c4
```

| Building Block | What it isolates | What it does |
|---|---|---|
| **chroot** | Filesystem (what files the process sees) | Changing the root directory for the process |
| **Namespaces** | System resources (PID tree, network, mounts, hostname) | Giving the process its own view of system resources |
| **Cgroups** | Resource usage (CPU, memory, I/O limits) | Putting a budget on how much the process can consume |

> 💡 **Key insight:** A container = chroot + namespaces + cgroups. Docker packages these three primitives into a convenient tool.

---

## 2️⃣ chroot — The Original Isolation (History)

### 📜 What Is chroot?

**`chroot`** (change root) is the oldest isolation primitive in Unix — it dates back to 1979. It changes the apparent root directory (`/`) for a process and its children. The process can't see files outside its new root.

```mermaid
flowchart LR
    subgraph RealFS["Real Filesystem"]
        A["/"]
        B["/bin"]
        C["/etc"]
        D["/home"]
        E["/var"]
    end

    subgraph chrootView["chroot view (what the process sees)"]
        F["/  ← actually /var/container-root/"]
        G["/bin  ← actually /var/container-root/bin/"]
        H["/etc  ← actually /var/container-root/etc/"]
    end

    RealFS -.->|"chroot confines process to subtree"| chrootView

    style F fill:#ff6b6b,color:#fff
    style A fill:#4ecdc4,color:#fff
```

### 📝 How chroot Works

```bash
# Without chroot — process sees the real root
$ ls /
bin   etc   home   var   usr   ...

# With chroot — process sees a different "root"
$ mkdir -p /var/container-root
$ cp -r /bin /lib /lib64 /var/container-root/  # copy essentials
$ chroot /var/container-root /bin/bash
# Now inside the chroot:
$ ls /
bin   lib   lib64   # only what was copied — no /etc, /home, /var
```

The process inside the chroot **cannot escape** — it can't see `/etc/passwd`, `/home`, or anything outside its new root.

### 📋 chroot Limitations (Why More Is Needed)

chroot alone is **not** a container:

| Problem with chroot alone | Solution |
|---|---|
| Process can still see **all processes** (PID namespace not isolated) | Need **PID namespace** |
| Process shares the **same network** (no isolation) | Need **network namespace** |
| Process shares the **same hostname** | Need **UTS namespace** |
| Process can **mount/unmount** anything | Need **mount namespace** |
| Process can consume **all CPU/memory** | Need **cgroups** |
| **Root user in chroot = root on host** (security hole) | Need **user namespace** |

> 🧭 **Takeaway:** chroot was the first step. It isolates the filesystem, but nothing else. Modern containers add namespaces (for full isolation) and cgroups (for resource limits) on top of chroot.

---

## 3️⃣ Namespaces — The Core of Container Isolation

### 📊 What Is a Namespace?

A **namespace** wraps a global system resource so it appears to processes inside the namespace that they have their own isolated instance of that resource. The Linux kernel provides several namespace types.

```mermaid
flowchart TD
    A["Linux Kernel Namespaces"] --> B["PID<br/>Process isolation"]
    A --> C["NET<br/>Network isolation"]
    A --> D["MOUNT<br/>Filesystem mount isolation"]
    A --> E["UTS<br/>Hostname isolation"]
    A --> F["IPC<br/>Inter-process communication"]
    A --> G["USER<br/>UID/GID mapping"]
    A --> H["CGROUP<br/>Cgroup view isolation"]

    B --> B1["Container sees its own<br/>process tree (PID 1)"]
    C --> C1["Container has its own<br/>interfaces, routes, firewall"]
    D --> D1["Container can mount/unmount<br/>without affecting host"]
    E --> E1["Container has its own<br/>hostname"]
    F --> F1["Container has its own<br/>IPC semaphores/queues"]
    G --> G1["Root in container =<br/>non-root on host"]
    H --> H1["Container has its own<br/>cgroup hierarchy view"]

    style A fill:#4ecdc4,color:#fff
    style B fill:#bbdefb
    style C fill:#c8e6c9
    style D fill:#fff9c4
    style E fill:#ffe0b2
```

### 📋 The 4 Namespaces Used in This Project

| Namespace | Flag | What it isolates | Effect |
|---|---|---|---|
| **PID** | `--pid` | Process IDs | Container sees only its own processes (starts at PID 1) |
| **UTS** | `--uts` | Hostname / domain name | Container has its own hostname (independent of host) |
| **NET** | `--net` | Network stack | Container has its own interfaces, routes, ports |
| **MOUNT** | `--mount` | Mount points | Container can mount filesystems without affecting host |

### 📋 The Other Namespaces (For Context)

| Namespace | What it does | Used in production containers? |
|---|---|---|
| **IPC** | Isolates System V IPC, POSIX message queues | ✅ Yes (less common) |
| **USER** | Maps UIDs/GIDs — root inside container = non-root outside | ✅ Yes (critical for security) |
| **CGROUP** | Isolates the cgroup hierarchy view | ✅ Yes (newer, since Linux 4.6) |

> 💡 Docker uses **all 7 namespaces** by default. This project uses 4 to keep it manageable, which is enough to show the core concept.

---

## 4️⃣ Cgroups — Resource Limits

### 📊 What Are Cgroups?

**cgroups** (control groups) are a Linux kernel feature that limits, accounts for, and isolates the resource usage (CPU, memory, disk I/O, network) of a collection of processes.

```mermaid
flowchart LR
    A["Container Process"] --> B["Cgroup"]
    B --> C{"Resource Limits"}
    C --> D["CPU: max 50%"]
    C --> E["Memory: max 512MB"]
    C --> F["Disk I/O: max 10MB/s"]
    C --> G["Network: max 1Gbps"]

    D --> H["If exceeded →<br/>throttled or OOM-killed"]
    E --> H
    F --> H
    G --> H

    style A fill:#4ecdc4,color:#fff
    style B fill:#f9a825,color:#000
    style H fill:#ff6b6b,color:#fff
```

### 📋 What Cgroups Control

| Resource | What you can limit | Example |
|---|---|---|
| **CPU** | CPU shares, quotas, periods | "This container gets max 1 CPU core" |
| **Memory** | RAM limit + swap limit | "This container gets max 512MB RAM" |
| **Block I/O** | Disk read/write bandwidth | "This container gets max 10MB/s disk I/O" |
| **Network** | Network bandwidth (via tc) | "This container gets max 100Mbps" |
| **PIDs** | Max number of processes | "This container can spawn max 100 processes" |

### 📝 Cgroups vs Namespaces

| | Namespaces | Cgroups |
|---|---|---|
| **What they do** | **Isolate** (what you can see/access) | **Limit** (how much you can use) |
| **Question they answer** | "Can this process see other processes?" | "How much CPU/memory can this process use?" |
| **In short** | Separate views of the system | A budget for each process tree |

> 🧭 **Important:** This project focuses on namespaces (isolation). Cgroups (resource limits) are mentioned for completeness — they're the other half of what makes a container a container. Docker's `--memory=512m` and `--cpus=1` flags use cgroups under the hood.

---

## 5️⃣ Building the Container — Step by Step

The container is built manually with the `unshare` command. The steps below use **Fedora** as the host (with `manishbishwakarma@fedora` prompt). Ubuntu commands are identical unless noted.

### 📋 Project Setup

```mermaid
flowchart TD
    A["Host System<br/>manishbishwakarma@fedora"] --> B["1. unshare command<br/>creates namespaces"]
    B --> C["Container Process<br/>(PID 1 inside namespace)"]
    C --> D["2. Isolated PID tree"]
    C --> E["3. Isolated hostname<br/>(devops-container)"]
    C --> F["4. Isolated network<br/>(loopback only at first)"]
    C --> G["5. Isolated filesystem<br/>(mount namespace)"]

    H["Host (separate terminal)"] --> I["6. Create veth pair"]
    I --> J["7. Move veth-cont into container"]
    J --> K["8. Assign IPs & bring up"]
    K --> L["9. Test connectivity<br/>ping + curl"]

    style A fill:#4ecdc4,color:#fff
    style C fill:#ff6b6b,color:#fff
    style L fill:#81c784,color:#000
```

### 📦 Prerequisites (Fedora vs Ubuntu)

```bash
# Fedora — install iproute (for ip command)
manishbishwakarma@fedora:~$ sudo dnf install -y iproute iputils curl

# Ubuntu — install iproute2 + iputils-ping + curl
$ sudo apt update && sudo apt install -y iproute2 iputils-ping curl
```

> 💡 The `unshare` command is part of `util-linux` — installed by default on both Fedora and Ubuntu. The `ip` command comes from `iproute` (Fedora) or `iproute2` (Ubuntu).

---

## 6️⃣ Step 1 — Creating the Container with `unshare`

### 📝 The Command

```bash
manishbishwakarma@fedora:~$ sudo unshare --pid --uts --net --mount --fork --mount-proc bash
```

### 📊 Breaking Down the Flags

```mermaid
flowchart LR
    A["unshare"] --> B["--pid"]
    A --> C["--uts"]
    A --> D["--net"]
    A --> E["--mount"]
    A --> F["--fork"]
    A --> G["--mount-proc"]
    A --> H["bash"]

    B --> B1["New PID namespace<br/>container sees its own process tree"]
    C --> C1["New UTS namespace<br/>container has own hostname"]
    D --> D1["New network namespace<br/>container has own network stack"]
    E --> E1["New mount namespace<br/>container has own filesystem mounts"]
    F --> F1["Fork — run bash as PID 1<br/>in the new namespace"]
    G --> G1["Mount /proc correctly<br/>so ps works in the new PID ns"]
    H --> H1["Run bash shell<br/>as the container's main process"]

    style A fill:#4ecdc4,color:#fff
    style B fill:#bbdefb
    style F1 fill:#ff6b6b,color:#fff
```

| Flag | Stands for | What it does |
|---|---|---|
| **`--pid`** | PID namespace | New process tree — container sees only its own processes |
| **`--uts`** | UTS namespace | New hostname — container has its own identity |
| **`--net`** | Network namespace | New network stack — container has its own interfaces |
| **`--mount`** | Mount namespace | New mount points — container can mount without affecting host |
| **`--fork`** | Fork | Run the command (bash) as the first process (PID 1) in the new namespace |
| **`--mount-proc`** | Mount /proc | Mounts `/proc` so `ps` works correctly in the new PID namespace |

> 💡 **Why `--fork`?** Without `--fork`, `unshare` itself becomes PID 1, and when it exits, the namespace is destroyed. With `--fork`, bash becomes PID 1 — the namespace stays alive as long as bash is running.

> 🧭 **Why `--mount-proc`?** `/proc` reflects the PID namespace it's mounted in. If you don't remount it, `ps` inside the container would show the **host's** processes (defeating the purpose of PID isolation).

### Inside the Container

```bash
# inside the container; the prompt looks the same, but the shell is isolated
bash-5.1#
```

---

## 7️⃣ Step 2 — Exploring PID Isolation

### 📝 Verifying the Container's PID 1

```bash
bash-5.1# echo $$
1
```

**`$$`** is the PID of the current shell. Inside the container, it's `1`. On the host, it would be a much higher number.

### 📝 Checking the Process Tree

```bash
bash-5.1# ps -ef
UID        PID  PPID  C STIME TTY          TIME CMD
root         1     0  0 14:30 ?        00:00:00 bash
root         2     1  0 14:30 ?        00:00:00 ps -ef
```

Only **two processes** are visible — bash (PID 1) and ps (PID 2). On the host, there would be hundreds of processes (sshd, systemd, docker, etc.).

### 🎯 Why This Matters

```mermaid
flowchart TD
    subgraph Host["Host System (real PID tree)"]
        A["PID 1: systemd"]
        B["PID 742: sshd"]
        C["PID 9947: unshare (container)"]
        D["PID 1337: bash"]
        E["PID 5000: docker"]
        F["...hundreds more..."]
    end

    subgraph Container["Container (isolated PID tree)"]
        G["PID 1: bash ← container's view"]
        H["PID 2: ps ← only sees these two"]
    end

    C -->|"creates"| Container
    Container -.->|"cannot see"| Host

    style A fill:#4ecdc4,color:#fff
    style G fill:#ff6b6b,color:#fff
    style C fill:#f9a825,color:#000
```

> 🧭 **Kubernetes parallel:** In Kubernetes, the container's entry point becomes PID 1. That's why if PID 1 dies, the container dies — and Kubernetes restarts the pod. This is the same mechanism.

---

## 8️⃣ Step 3 — Hostname Isolation (UTS Namespace)

### 📝 Checking and Changing the Hostname

```bash
# Inside the container — check current hostname
bash-5.1# hostname
manishbishwakarma-fedora    # inherited from host at creation time

# Change it inside the container
bash-5.1# hostname devops-container

# Verify the change
bash-5.1# hostname
devops-container
```

### 📊 UTS Namespace Isolation

```mermaid
flowchart LR
    subgraph Host["Host System"]
        A["hostname: manishbishwakarma-fedora<br/>(unchanged)"]
    end

    subgraph Container["Container (UTS namespace)"]
        B["hostname: devops-container<br/>(changed, isolated)"]
    end

    A -.->|"completely independent"| B

    style A fill:#4ecdc4,color:#fff
    style B fill:#ff6b6b,color:#fff
```

**On the host (separate terminal):**

```bash
manishbishwakarma@fedora:~$ hostname
manishbishwakarma-fedora    # ← host hostname unchanged!
```

This is why containers behave like separate machines: each has its own hostname, independent of the host.

---

## 9️⃣ Step 4 — Viewing Namespace Objects in /proc

### 📝 Listing Namespace Symlinks

```bash
bash-5.1# ls -l /proc/$$/ns
total 0
lrwxrwxrwx 1 root root 0 Nov 23 14:30 cgroup -> cgroup:[4026531835]
lrwxrwxrwx 1 root root 0 Nov 23 14:30 ipc -> ipc:[4026531839]
lrwxrwxrwx 1 root root 0 Nov 23 14:30 mnt -> mnt:[4026532469]
lrwxrwxrwx 1 root root 0 Nov 23 14:30 net -> net:[4026532471]
lrwxrwxrwx 1 root root 0 Nov 23 14:30 pid -> pid:[4026532470]
lrwxrwxrwx 1 root root 0 Nov 23 14:30 user -> user:[4026531837]
lrwxrwxrwx 1 root root 0 Nov 23 14:30 uts -> uts:[4026532468]
```

### 📊 What These Symlinks Mean

```mermaid
flowchart TD
    A["/proc/$$/ns/"] --> B["Each file = a namespace type"]
    B --> C["The number in brackets<br/>= kernel namespace ID"]
    C --> D["Processes with the same ID<br/>= in the same namespace"]
    C --> E["Processes with different IDs<br/>= in different namespaces"]

    F["Example:<br/>mnt -> mnt:[4026532469]"] --> G["This process is in mount namespace<br/>with kernel ID 4026532469"]

    style A fill:#4ecdc4,color:#fff
    style C fill:#f9a825,color:#000
    style D fill:#c8e6c9
    style E fill:#ffcdd2
```

> 💡 **How to verify isolation:** Run the same `ls -l /proc/$$/ns` on the **host**. The namespace IDs will be **different** — proving the container is in its own isolated namespaces.

---

## 🔟 Step 5 — Container Networking (The Big Challenge)

### 📝 Checking the Container's Initial Network

```bash
bash-5.1# ip addr
1: lo: <LOOPBACK> mtu 65536
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
```

Only the **loopback interface** exists. No Ethernet, no external IP, no connectivity to anything. This is the state when a container is first created — **completely isolated from the network**.

### 📊 The Problem & Solution

```mermaid
flowchart TD
    A["Container just created"] --> B["Only loopback interface<br/>No external connectivity"]
    B --> C["Need to connect container<br/>to host/network"]

    C --> D["Solution: VETH pair<br/>(Virtual Ethernet pair)"]
    D --> E["veth-host ← stays on host"]
    D --> F["veth-cont ← moves into container"]
    E -.->|"virtual cable —<br/>traffic flows both ways"| F

    G["Host side: assign 10.0.0.1/24"] -.-> E
    H["Container side: assign 10.0.0.2/24"] -.-> F

    style A fill:#4ecdc4,color:#fff
    style D fill:#f9a825,color:#000
    style E fill:#bbdefb
    style F fill:#c8e6c9
```

### 🎯 What Is a VETH Pair?

A **VETH pair** (Virtual Ethernet pair) is a virtual cable. It's two network interfaces connected to each other — anything sent on one end comes out the other end.

```mermaid
flowchart LR
    A["veth-host<br/>(on host)"] <==>| "virtual Ethernet cable<br/>(traffic flows both ways)" | B["veth-cont<br/>(in container)"]

    style A fill:#bbdefb
    style B fill:#c8e6c9
```

> 🧭 **DevOps parallel:** When Docker creates a container, it does exactly this — creates a veth pair, moves one end into the container's network namespace, assigns IPs, and connects the host side to a bridge (`docker0`). Kubernetes uses CNI plugins (Calico, Flannel) that do the same thing at scale.

---

## 1️⃣1️⃣ Step 6 — Creating the VETH Pair (On the Host)

**Switch to a separate terminal on the host** (don't exit the container):

### 📝 Create the VETH Pair

```bash
manishbishwakarma@fedora:~$ sudo ip link add veth-host type veth peer name veth-cont
```

### 📊 Breaking Down the Command

```mermaid
flowchart LR
    A["ip link add"] --> B["veth-host"]
    A --> C["type veth"]
    A --> D["peer name veth-cont"]

    A --> A1["Manage network interfaces<br/>Add a new one"]
    B --> B1["Name of the FIRST interface<br/>(stays on host)"]
    C --> C1["Type: virtual Ethernet pair"]
    D --> D1["Name of the SECOND interface<br/>(the peer — will move to container)"]

    style A fill:#4ecdc4,color:#fff
    style B fill:#bbdefb
    style D fill:#c8e6c9
```

| Part | Meaning |
|---|---|
| **`ip link add`** | Add a new network interface |
| **`veth-host`** | Name of the first interface (stays on host) |
| **`type veth`** | Type: virtual Ethernet pair |
| **`peer name veth-cont`** | Name of the connected peer interface |

### 📝 Verify Both Interfaces Were Created

```bash
manishbishwakarma@fedora:~$ ip addr | grep veth
5: veth-cont@if6: <BROADCAST,MULTICAST> mtu 1500 ...
6: veth-host@if5: <BROADCAST,MULTICAST> mtu 1500 ...
```

Both `veth-host` and `veth-cont` now exist on the host. The next step moves `veth-cont` into the container.

---

## 1️⃣2️⃣ Step 7 — Moving the Interface into the Container

### 📝 Find the Container's Process ID

```bash
manishbishwakarma@fedora:~$ ps -ef | grep unshare
root      9947     1  0 14:30 ?  00:00:00 unshare --pid --uts --net --mount --fork --mount-proc bash
```

The container's PID is **9947** (this number will vary — use whatever you see).

### 📝 Move `veth-cont` into the Container's Network Namespace

```bash
manishbishwakarma@fedora:~$ sudo ip link set veth-cont netns 9947
```

### 📊 What This Command Does

```mermaid
flowchart LR
    A["ip link set veth-cont"] --> B["netns 9947"]
    A --> A1["Modify the interface veth-cont"]
    B --> B1["Move it into the network namespace<br/>of process 9947 (the container)"]

    C["Before:<br/>veth-cont is on the host"] --> D["After:<br/>veth-cont is inside the container"]

    style A fill:#4ecdc4,color:#fff
    style B1 fill:#f9a825,color:#000
    style D fill:#c8e6c9
```

| Part | Meaning |
|---|---|
| **`ip link set`** | Modify a network interface |
| **`veth-cont`** | The interface to move |
| **`netns 9947`** | Move it into the network namespace of PID 9947 |

### 📝 Verify It's Gone from the Host

```bash
manishbishwakarma@fedora:~$ ip addr | grep veth-cont
# (no output — veth-cont is no longer on the host)
```

### 📝 Verify It's Now in the Container

**Back in the container terminal:**

```bash
bash-5.1# ip addr
1: lo: <LOOPBACK> mtu 65536 ...
2: veth-cont@if6: <BROADCAST,MULTICAST> mtu 1500 ...
    link/ether 26:62:12:8c:91:0a brd ff:ff:ff:ff:ff:ff
```

The container now has the `veth-cont` interface — one end of the virtual cable.

---

## 1️⃣3️⃣ Step 8 — Configuring the Host Side

### 📝 Assign an IP to `veth-host` and Bring It Up

```bash
# Assign IP address 10.0.0.1/24 to veth-host
manishbishwakarma@fedora:~$ sudo ip addr add 10.0.0.1/24 dev veth-host

# Bring the interface up (new interfaces start DOWN)
manishbishwakarma@fedora:~$ sudo ip link set veth-host up

# Verify
manishbishwakarma@fedora:~$ ip addr show veth-host
6: veth-host@if5: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 ...
    link/ether 26:62:12:8c:91:0a brd ff:ff:ff:ff:ff:ff
    inet 10.0.0.1/24 scope global veth-host
```

> 💡 **Why `ip link set ... up`?** New network interfaces start in the **DOWN** state and pass no traffic until they are brought UP.

---

## 1️⃣4️⃣ Step 9 — Configuring the Container Side

**Back in the container terminal:**

### 📝 Assign IP, Bring Up Interface, and Enable Loopback

```bash
# Assign IP address 10.0.0.2/24 to veth-cont
bash-5.1# ip addr add 10.0.0.2/24 dev veth-cont

# Bring up the container's veth interface
bash-5.1# ip link set veth-cont up

# Bring up the loopback interface (it's down by default in a new net namespace)
bash-5.1# ip link set lo up

# Verify everything is up
bash-5.1# ip addr
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536
    inet 127.0.0.1/8 scope host lo
2: veth-cont@if6: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500
    inet 10.0.0.2/24 scope global veth-cont
```

### 📊 The Final Network Topology

```mermaid
flowchart LR
    subgraph Host["Host System"]
        A["lo: 127.0.0.1"]
        B["veth-host: 10.0.0.1/24 ← UP"]
    end

    subgraph Container["Container (network namespace)"]
        C["lo: 127.0.0.1 ← UP"]
        D["veth-cont: 10.0.0.2/24 ← UP"]
    end

    B <==>| "virtual cable" | D

    E["ping 10.0.0.1 ← works!"] -.-> D
    F["ping 10.0.0.2 ← works!"] -.-> B

    style B fill:#bbdefb
    style D fill:#c8e6c9
    style A fill:#fff9c4
    style C fill:#fff9c4
```

> 🧭 **Critical:** Bring up **both** the veth interface and the loopback interface inside the container. A down loopback is a common gotcha: without it, local networking and DNS resolution do not work.

---

## 1️⃣5️⃣ Step 10 — Testing Connectivity

### 📝 From Container → Host

```bash
# Inside the container — ping the host's veth IP
bash-5.1# ping -c 3 10.0.0.1
PING 10.0.0.1 (10.0.0.1) 56(84) bytes of data.
64 bytes from 10.0.0.1: icmp_seq=1 ttl=64 time=0.095 ms
64 bytes from 10.0.0.1: icmp_seq=2 ttl=64 time=0.058 ms
64 bytes from 10.0.0.1: icmp_seq=3 ttl=64 time=0.060 ms

--- 10.0.0.1 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

### 📝 From Host → Container

```bash
# On the host — ping the container's veth IP
manishbishwakarma@fedora:~$ ping -c 3 10.0.0.2
PING 10.0.0.2 (10.0.0.2) 56(84) bytes of data.
64 bytes from 10.0.0.2: icmp_seq=1 ttl=64 time=0.072 ms
64 bytes from 10.0.0.2: icmp_seq=2 ttl=64 time=0.058 ms
64 bytes from 10.0.0.2: icmp_seq=3 ttl=64 time=0.060 ms

--- 10.0.0.2 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss
```

**Bidirectional connectivity works!** The container can talk to the host, and the host can talk to the container.

---

## 1️⃣6️⃣ Step 11 — Filesystem Isolation (Mount Namespace)

### 📝 Mount a tmpfs Inside the Container

```bash
# Create a mount point
bash-5.1# mkdir -p /mnt/data

# Mount a tmpfs (RAM-based filesystem)
bash-5.1# mount -t tmpfs tmpfs /mnt/data

# Verify the mount
bash-5.1# mount | grep data
tmpfs on /mnt/data type tmpfs (rw,relatime,inode64)

# Check disk usage
bash-5.1# df -h /mnt/data
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           3.5G     0  3.5G   0% /mnt/data
```

### 📊 What Is tmpfs?

```mermaid
flowchart LR
    A["tmpfs"] --> B["Files stored in RAM<br/>(not on disk)"]
    A --> C["Extremely fast read/write"]
    A --> D["Files disappear when<br/>the container stops"]

    E["Normal disk filesystem<br/>(ext4, xfs)"] --> F["Files stored on disk"]
    E --> G["Slower than RAM"]
    E --> H["Files persist across reboots"]

    style A fill:#4ecdc4,color:#fff
    style E fill:#fff9c4
```

| `mount -t tmpfs tmpfs /mnt/data` | Meaning |
|---|---|
| **`mount`** | Mount a filesystem |
| **`-t tmpfs`** | **T**ype: tmpfs (RAM-based) |
| **`tmpfs`** | Source (tmpfs doesn't need a real device) |
| **`/mnt/data`** | Mount point (where to attach it) |

### 📋 Mount Namespace Isolation

Because `--mount` was used when the container was created, this mount is **invisible to the host**:

```bash
# On the host — check if /mnt/data exists or if tmpfs is mounted
manishbishwakarma@fedora:~$ mount | grep /mnt/data
# (no output — the mount is isolated to the container's mount namespace)
```

> 🧭 **Docker parallel:** Docker uses **overlayfs** (a more advanced filesystem) for container layers. When you `docker run`, Docker mounts an overlayfs as the container's root filesystem. The principle is the same — the mount namespace isolates it from the host.

---

## 1️⃣7️⃣ Step 12 — Debugging Container-to-Service Connectivity

This simulates a common debugging task: checking whether a container can reach a service on the host.

### 📝 Start an HTTP Server on the Host

```bash
# On the host — start a Python HTTP server on port 8080
manishbishwakarma@fedora:~$ python3 -m http.server 8080
Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
```

### 📝 Test from the Container

```bash
# Inside the container — curl the host's HTTP server
bash-5.1# curl http://10.0.0.1:8080
<!DOCTYPE HTML>
<html>
<head><title>Directory listing for /</title></head>
<body>
<h1>Directory listing for /</h1>
<hr>
<ul>
<li><a href="Desktop/">Desktop/</a>
<li><a href="Documents/">Documents/</a>
...
```

### 📊 The Connectivity Test

```mermaid
sequenceDiagram
    participant C as Container (10.0.0.2)
    participant H as Host (10.0.0.1:8080)

    Note over C: curl http://10.0.0.1:8080
    C->>H: HTTP GET / (via veth pair)
    H->>H: Python http.server handles request
    H-->>C: HTTP 200 OK + directory listing HTML
    Note over C: ✓ Connection successful!
    Note over H: Logs: "GET / from 10.0.0.2"
```

### 📝 Verify on the Host

The host terminal running Python shows:

```bash
manishbishwakarma@fedora:~$ python3 -m http.server 8080
Serving HTTP on 0.0.0.0 port 8080 (http://0.0.0.0:8080/) ...
10.0.0.2 - - [16/Dec/2026 14:35:42] "GET / HTTP/1.1" 200 -
```

The log shows the request came from `10.0.0.2` (the container's IP). The connection is working.

> 🧭 **Kubernetes parallel:** This is exactly the kind of test engineers run when debugging connectivity between a Kubernetes pod and a service. "Can my container reach the database? Can it reach the external API?" The `curl` test from inside the container is a standard debugging pattern.

---

## 1️⃣8️⃣ Step 13 — Exiting the Container

### 📝 Exit and Verify the Host

```bash
# Inside the container — exit
bash-5.1# exit
exit

# Back on the host — verify the PID changed
manishbishwakarma@fedora:~$ echo $$
5002    # ← a normal PID, not 1 — we're back on the host
```

When you exit, the container's PID 1 (bash) dies, and **all the namespaces created here are destroyed**. The veth interfaces disappear, the tmpfs is unmounted, the hostname reverts. Everything built here is gone, the same as when a Docker container is stopped.

### 📊 Container Lifecycle

```mermaid
flowchart LR
    A["unshare ... bash"] --> B["Namespaces created"]
    B --> C["Container runs<br/>(PID 1, isolated)"]
    C --> D["Configure networking<br/>(veth, IPs)"]
    D --> E["Mount filesystems<br/>(tmpfs)"]
    E --> F["Run tasks<br/>(curl, ping)"]
    F --> G["exit"]
    G --> H["PID 1 dies"]
    H --> I["Namespaces destroyed<br/>Everything cleaned up"]

    style A fill:#4ecdc4,color:#fff
    style C fill:#f9a825,color:#000
    style I fill:#ff6b6b,color:#fff
```

---

## 1️⃣9️⃣ What Docker Automates

Each step done manually here has an automatic counterpart in `docker run`:

```mermaid
flowchart TD
    A["docker run nginx"] --> B["1. Create namespaces<br/>(unshare — PID, UTS, NET, MOUNT, IPC, USER, CGROUP)"]
    B --> C["2. Set up filesystem<br/>(chroot/pivot_root + overlayfs)"]
    C --> D["3. Create veth pair<br/>(ip link add veth type veth)"]
    D --> E["4. Move veth into container<br/>(ip link set netns)"]
    E --> F["5. Connect host side to bridge<br/>(docker0)"]
    F --> G["6. Assign IPs, bring up interfaces"]
    G --> H["7. Apply cgroup limits<br/>(CPU, memory)"]
    H --> I["8. Run the entrypoint<br/>(as PID 1)"]

    J["You did all 8 steps<br/>MANUALLY in this project"] -.-> A

    style A fill:#4ecdc4,color:#fff
    style J fill:#bbdefb
    style I fill:#81c784,color:#000
```

| Done manually here | What Docker automates |
|---|---|
| `unshare --pid --uts --net --mount --fork --mount-proc bash` | Creates all 7 namespaces |
| `hostname devops-container` | Sets hostname from container name |
| `ip link add veth-host type veth peer name veth-cont` | Creates veth pair automatically |
| `ip link set veth-cont netns <PID>` | Moves veth into container namespace |
| `ip addr add 10.0.0.x/24 dev veth-*` | Assigns IP from docker bridge subnet |
| `ip link set veth-* up` | Brings interfaces up |
| `mount -t tmpfs tmpfs /mnt/data` | Mounts overlayfs as container root |
| (not covered — cgroups) | Applies CPU/memory limits from `--memory`, `--cpus` flags |

> 🧭 **Takeaway:** Docker is a convenience wrapper around kernel features that have existed since 2002 (namespaces) and 2007 (cgroups). Understanding these primitives helps with debugging at the kernel level, not only at the Docker level.

---

## 2️⃣0️⃣ Fedora vs Ubuntu Command Reference

All commands in this project work identically on Fedora and Ubuntu. The only differences are package installation:

| Task | Fedora | Ubuntu |
|---|---|---|
| **Install iproute** | `sudo dnf install -y iproute` | `sudo apt install -y iproute2` |
| **Install ping** | `sudo dnf install -y iputils` | `sudo apt install -y iputils-ping` |
| **Install curl** | `sudo dnf install -y curl` | `sudo apt install -y curl` |
| **Install util-linux (unshare)** | Pre-installed | Pre-installed |
| **unshare command** | `sudo unshare --pid --uts --net --mount --fork --mount-proc bash` | Same |
| **ip link add** | `sudo ip link add veth-host type veth peer name veth-cont` | Same |
| **ip link set netns** | `sudo ip link set veth-cont netns <PID>` | Same |
| **ip addr add** | `sudo ip addr add 10.0.0.1/24 dev veth-host` | Same |
| **mount tmpfs** | `mount -t tmpfs tmpfs /mnt/data` | Same |
| **curl** | `curl http://10.0.0.1:8080` | Same |
| **hostname** | `hostname devops-container` | Same |

> 💡 All the container commands (`unshare`, `ip`, `mount`, `curl`, `ping`, `hostname`) are part of core Linux utilities and work the same on both distros. Only the package manager differs.

---

## 🧾 Summary

| Concept | One-line takeaway |
|---|---|
| **Container** | Not a VM; a normal Linux process with namespaces + cgroups + chroot applied. |
| **Docker doesn't create containers** | Linux does. Docker automates the kernel features. |
| **chroot** | Changes the apparent root directory — oldest isolation primitive (1979). Isolates filesystem only. |
| **chroot limitation** | Doesn't isolate PID, network, hostname, or resources — needs namespaces + cgroups. |
| **Namespaces** | Kernel feature that isolates system resources. Each container gets its own view. |
| **PID namespace** | Isolates process tree. Container sees only its own processes (starts at PID 1). |
| **UTS namespace** | Isolates hostname. Container has its own hostname independent of host. |
| **NET namespace** | Isolates network stack. Container has its own interfaces, routes, ports. |
| **MOUNT namespace** | Isolates mount points. Container can mount without affecting host. |
| **IPC namespace** | Isolates inter-process communication (semaphores, message queues). |
| **USER namespace** | Maps UIDs — root inside container = non-root on host. Security feature. |
| **CGROUP namespace** | Isolates cgroup hierarchy view. |
| **Cgroups** | Control groups — limit resource usage (CPU, memory, I/O, PIDs). |
| **Cgroups vs namespaces** | Namespaces = isolation (what you see). Cgroups = limits (how much you use). |
| **`unshare`** | Command that creates new namespaces and runs a process inside them. |
| **`unshare --pid`** | Create new PID namespace. |
| **`unshare --uts`** | Create new UTS (hostname) namespace. |
| **`unshare --net`** | Create new network namespace. |
| **`unshare --mount`** | Create new mount namespace. |
| **`unshare --fork`** | Run the command as PID 1 in the new namespace (not unshare itself). |
| **`unshare --mount-proc`** | Mount /proc in the new PID namespace so `ps` works correctly. |
| **`echo $$`** | Print current shell's PID. Inside container = 1. |
| **`ls -l /proc/$$/ns`** | Show namespace symlinks — each bracketed number is a kernel namespace ID. |
| **VETH pair** | Virtual Ethernet pair — two connected interfaces. Traffic on one end comes out the other. |
| **`ip link add veth-host type veth peer name veth-cont`** | Create a veth pair. |
| **`ip link set veth-cont netns <PID>`** | Move an interface into a container's network namespace. |
| **`ip addr add 10.0.0.1/24 dev veth-host`** | Assign an IP address to an interface. |
| **`ip link set veth-host up`** | Bring an interface up (new interfaces start DOWN). |
| **`ip link set lo up`** | Bring up loopback (down by default in new net namespace — common gotcha). |
| **tmpfs** | RAM-based filesystem. Fast, but files disappear when container stops. |
| **`mount -t tmpfs tmpfs /mnt/data`** | Mount a tmpfs at /mnt/data. |
| **overlayfs** | Advanced filesystem Docker uses for container layers (not covered here). |
| **Container networking** | Docker creates veth pairs + connects to docker0 bridge automatically. Same principle. |
| **Kubernetes CNI** | Calico/Flannel do the same veth pair creation at scale. |
| **PID 1** | The container's main process. If it dies, the container dies. Same as Kubernetes entrypoint. |
| **`curl http://10.0.0.1:8080`** | Test container-to-host connectivity. Standard debugging pattern. |
| **`exit` from container** | PID 1 dies → all namespaces destroyed → everything cleaned up. |
| **Docker = automation** | `docker run` does all 8 steps (namespaces, fs, veth, IPs, cgroups, entrypoint) automatically. |
| **Fedora vs Ubuntu** | Only package manager differs. All container commands (`unshare`, `ip`, `mount`) are identical. |
| **DevOps relevance** | Understanding namespaces and cgroups means debugging at the kernel level, not only through Docker. This is the foundation of all containerized infrastructure. |
