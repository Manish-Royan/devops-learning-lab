# 2. Namespaces — How Linux Isolates Everything

> **Goal:** Understand Linux namespaces — the kernel feature that gives each container its own private view of the system. Master all 8 namespace types (PID, NET, MNT, UTS, IPC, USER, CGROUP, TIME), the three syscalls that create them (`clone`/`unshare`/`setns`), how namespaces pair with cgroups to create containers, and why Docker didn't invent isolation — Linux did.

---

## 📍 The Question Every DevOps Engineer Asks

When people say containers share the operating system, the next question is usually: **"Then how are they separate?"**

The answer lies in two Linux features: **namespaces** and **cgroups**.

- **Namespaces** decide what a process can **see**
- **Cgroups** decide how much a process can **use**

In short: **seeing** and **using**, **privacy** and **limits**.

![How a Process Becomes a Container](./namespaces-images/01-process-becomes-container.png)

> 🧭 **DevOps insight:** A container is not a virtual machine. It is a normal Linux process with isolation applied. Namespaces change what the process sees, and cgroups limit what it can consume.

---

## 1️⃣ The Core Idea — Same House, Different Windows

Without namespaces, every process in the house can see every room, drawer, process and network cable.

A **namespace** gives a process its own **private view** of part of the system. Same house, different windows.

```mermaid
flowchart TD
    A["Normal process"] --> B["Sees EVERYTHING:<br/>all processes, all files,<br/>all network, all users"]
    C["Namespaced process"] --> D["Sees ONLY its own:<br/>own processes, own files,<br/>own network, own identity"]

    E["Same Linux kernel"] --> F["Same house"]
    F --> B
    F --> D

    style A fill:#ff6b6b,color:#fff
    style C fill:#81c784,color:#000
    style E fill:#f9a825,color:#000
```


---

## 2️⃣ The 8 Namespace Types

Linux has several namespaces. Each one **hides a different thing**. Here are all 8 types currently in the Linux kernel:

![The 8 Namespace Types](./namespaces-images/07-eight-namespaces.png)

### 📊 Namespace Overview

| Namespace | Flag | What it isolates | Since |
|---|---|---|---|
| **PID** | `--pid` | Process IDs (process tree) | Linux 2.6.24 (2008) |
| **NET** | `--net` | Network stack (interfaces, routes, ports) | Linux 2.6.29 (2009) |
| **MNT** | `--mount` | Mount points (filesystem view) | Linux 2.4.19 (2002) |
| **UTS** | `--uts` | Hostname and domain name | Linux 2.6.19 (2006) |
| **IPC** | `--ipc` | Inter-process communication (semaphores, shared memory) | Linux 2.6.19 (2006) |
| **USER** | `--user` | User and group IDs (UID/GID mapping) | Linux 3.8 (2013) |
| **CGROUP** | `--cgroup` | Cgroup hierarchy view | Linux 4.6 (2016) |
| **TIME** | `--time` | System clock (monotonic and boot time) | Linux 5.6 (2020) |

> 🧭 **DevOps note:** Docker uses the first 6 by default (PID, NET, MNT, UTS, IPC, USER). The CGROUP and TIME namespaces are newer and used in more advanced setups. The first 6 explain 95% of what people mean by "container isolation."

---

## 3️⃣ PID Namespace — Process Isolation

### 📊 What It Does

Normally, every program can see every other program with `ps`. Inside a **PID namespace**, the container only sees its own processes. To it, it looks like **process number 1**. The rest of the machine disappears.

![PID Namespace Isolation](./namespaces-images/02-pid-namespace.png)

### 📝 See It In Action

```bash
# On the host — hundreds of processes
manishbishwakarma@fedora:~$ ps -ef | wc -l
312

# Inside a container — only 2 processes!
manishbishwakarma@fedora:~$ docker run -it --name demo-container alpine sh
/ # ps aux
PID   USER     TIME  COMMAND
    1 root      0:00 sh
    7 root      0:00 ps aux
```

The container's shell is **PID 1** — the first process in its isolated world. It can't see systemd, sshd, dockerd, or anything else on the host.

### 📋 Why This Matters

```mermaid
flowchart LR
    subgraph Host["Host (312 processes)"]
        A["systemd (PID 1)"]
        B["sshd (PID 742)"]
        C["dockerd (PID 1024)"]
        D["... 308 more ..."]
    end

    subgraph Container["Container A (PID namespace)"]
        E["sh (PID 1)"]
        F["ps (PID 7)"]
    end

    subgraph Container2["Container B (PID namespace)"]
        G["sh (PID 1)"]
        H["ps (PID 7)"]
    end

    Container -.->|"cannot see"| Host
    Container2 -.->|"cannot see"| Host
    Container -.->|"cannot see"| Container2

    style Host fill:#ffe0b2
    style Container fill:#c8e6c9
    style Container2 fill:#bbdefb
```

> 🧭 **Kubernetes parallel:** In Kubernetes, the container's entrypoint becomes PID 1. If PID 1 dies, the container dies — and Kubernetes restarts the pod. This is the same mechanism. The PID namespace is why each container sees only itself, even when 50 containers run on the same machine.

### 📝 Docker Demo: Two Containers, Same PIDs

```bash
# Terminal 1 — start container 1
manishbishwakarma@fedora:~$ docker run -it --name demo-container-1 alpine sh
/ # ps aux
PID   USER     TIME  COMMAND
    1 root      0:00 sh
    7 root      0:00 ps aux

# Terminal 2 — start container 2
manishbishwakarma@fedora:~$ docker run -it --name demo-container-2 alpine sh
/ # ps aux
PID   USER     TIME  COMMAND
    1 root      0:00 sh
    7 root      0:00 ps aux
```

**Both containers have PID 1 and PID 7**, and they are isolated from each other.

---

## 4️⃣ Network Namespace — Isolated Networking

### 📊 What It Does

Each network namespace can have its own:
- **Network interfaces** (eth0, lo, etc.)
- **IP addresses**
- **Routing tables**
- **Port assignments**
- **Firewall rules (iptables)**

Two containers can therefore both listen on **port 80** inside their own network namespace. From outside, they are mapped to different host ports when needed.

![Network Namespace Isolation](./namespaces-images/03-network-namespace.png)

### 📝 See It In Action

```bash
# On the host — full network
manishbishwakarma@fedora:~$ ip addr
1: lo: <LOOPBACK,UP> inet 127.0.0.1/8
2: eth0: <BROADCAST,MULTICAST,UP> inet 192.168.1.10/24

# Inside a container — isolated network (only loopback at first)
manishbishwakarma@fedora:~$ docker run -it alpine sh
/ # ip addr
1: lo: <LOOPBACK,UP> inet 127.0.0.1/8
# No eth0 visible — separate network namespace!
```

### 📋 How Docker Connects Container Networks

```mermaid
flowchart LR
    subgraph Host["Host Network Namespace"]
        A["eth0: 192.168.1.10"]
        B["docker0 bridge: 172.17.0.1"]
        C["veth-xyz (host side)"]
    end

    subgraph Container["Container Network Namespace"]
        D["eth0: 172.17.0.2"]
        E["lo: 127.0.0.1"]
    end

    C <==>| "veth pair<br/>(virtual cable)" | D
    B --> C

    style Host fill:#ffe0b2
    style Container fill:#c8e6c9
    style B fill:#bbdefb
```

> 🧭 **DevOps tip:** When Docker creates a container, it:
> 1. Creates a new network namespace
> 2. Creates a **veth pair** (virtual cable)
> 3. Moves one end into the container's namespace
> 4. Connects the other end to the `docker0` bridge on the host
> 5. Assigns an IP (like 172.17.0.2) to the container's interface
>
> This is what I did by hand in the "Build a Container from Scratch" project. Docker automates the same steps.

### 📋 Port Mapping = Network Namespace

```bash
# Two containers, both running on port 80 inside their namespaces
manishbishwakarma@fedora:~$ docker run -d -p 8080:80 nginx    # host:8080 → container:80
manishbishwakarma@fedora:~$ docker run -d -p 8081:80 nginx    # host:8081 → container:80
# Both work! No port conflict — each container has its own network namespace.
```

---

## 5️⃣ Mount Namespace — Filesystem Isolation

### 📊 What It Does

The mount namespace controls the **filesystem view**. One container can see `/` and think that's the whole disk. Another container can have a completely different set of folders. Host files stay hidden unless they are deliberately shared.

![Mount Namespace Isolation](./namespaces-images/04-mount-namespace.png)

### 📝 See It In Action

```bash
# On the host — full filesystem
manishbishwakarma@fedora:~$ ls /
bin  boot  dev  etc  home  lib  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var

# Inside a container — different filesystem view
manishbishwakarma@fedora:~$ docker run -it alpine sh
/ # ls /
bin  dev  etc  home  lib  media  mnt  opt  proc  root  run  sbin  srv  sys  tmp  usr  var
# Looks similar but these are DIFFERENT files — Alpine's minimal filesystem, not the host's
```

### 📋 Mount Namespace vs chroot

```mermaid
flowchart TD
    A["chroot (1979)"] --> B["Changes root directory"]
    B --> C["Weaker isolation<br/>easier to escape"]
    B --> D["Same mount table<br/>can see host mounts"]

    E["Mount namespace (2002)"] --> F["Isolates entire mount table"]
    F --> G["Stronger isolation<br/>harder to escape"]
    F --> H["Own mount points<br/>host mounts invisible"]

    style A fill:#ff6b6b,color:#fff
    style E fill:#81c784,color:#000
```

> 🧭 **Big upgrade from chroot:** `chroot` could change the root folder, but it was easier to escape. Mount namespaces are **stronger and cleaner** — the process has its own mount table, so it can't even see the host's mount points.

### 📋 Docker Volumes = Mount Namespace Sharing

```bash
# Share a host directory into a container's mount namespace
manishbishwakarma@fedora:~$ docker run -it -v /home/manishbishwakarma/data:/data alpine sh
/ # ls /data
# Contents of the host's /home/manishbishwakarma/data directory
```

When Docker says "volume mount," that's carefully sharing a folder across mount views.

---

## 6️⃣ UTS Namespace — Hostname Isolation

### 📊 What It Does

The **UTS namespace** lets a container have its own **hostname**. A web container can be called `web1` and a database container `db1`, without renaming the actual computer.

```bash
# On the host
manishbishwakarma@fedora:~$ hostname
manishbishwakarma-fedora

# Inside a container — different hostname
manishbishwakarma@fedora:~$ docker run -it --hostname web1 alpine sh
/ # hostname
web1
```

### 📋 What UTS Isolates

| Isolated by UTS | NOT isolated by UTS |
|---|---|
| **Hostname** (`hostname` command) | Network interfaces |
| **Domain name** (`domainname` command) | Process list |
| **NIS domain name** | Filesystem |

> 💡 **Why it's called UTS:** UTS stands for **U**nix **T**imesharing **S**ystem — a historical name from the original Unix `struct utsname` which stored the hostname and kernel version. The namespace isolates this structure.

---

## 7️⃣ IPC Namespace — Inter-Process Communication Isolation

### 📊 What It Does

The **IPC namespace** isolates inter-process communication resources — things like **shared memory**, **semaphores**, and **message queues**. Programs that talk through those channels stay in their own lane.

### 📋 What It Isolates

| IPC Resource | What it does |
|---|---|
| **System V shared memory** | `shmget`/`shmat` — memory shared between processes |
| **System V semaphores** | `semget` — synchronization primitives |
| **System V message queues** | `msgget` — message passing between processes |
| **POSIX message queues** | `mq_open` — modern message queues |

```bash
# On the host — see IPC resources
manishbishwakarma@fedora:~$ ipcs
------ Shared Memory Segments --------
------ Semaphore Arrays --------
------ Message Queues --------

# Inside a container — isolated IPC namespace (sees only its own)
manishbishwakarma@fedora:~$ docker run -it alpine sh
/ # ipcs
# Different, isolated IPC resources
```

> 🧭 **DevOps use case:** Without IPC namespaces, one container's shared memory segments would be visible to all other containers. With isolation, each container has its own IPC namespace — no interference.

---

## 8️⃣ User Namespace — Identity Isolation (The Safety Trick)

### 📊 What It Does

This is about **identity**. Inside the container, a process can see itself as **root** (UID 0). Outside, Linux can map that to a **normal unprivileged user** on the host.

![User Namespace Mapping](./namespaces-images/05-user-namespace.png)

### 📝 How UID Mapping Works

```mermaid
flowchart LR
    subgraph Container["Inside Container (user namespace)"]
        A["root<br/>UID 0<br/>all privileges inside"]
    end

    subgraph Host["On the Host (real system)"]
        B["UID 100000<br/>unprivileged user<br/>limited privileges"]
    end

    A -.->|"mapped to"| B

    C["root inside ≠ root outside"] --> D["If container is compromised,<br/>attacker is just UID 100000 on host<br/>— limited damage"]

    style A fill:#ff6b6b,color:#fff
    style B fill:#81c784,color:#000
    style D fill:#c8e6c9
```

### 📋 The Mapping Table

| Inside container | On the host |
|---|---|
| UID 0 (root) | UID 100000 (unprivileged) |
| UID 1 | UID 100001 |
| UID 2 | UID 100002 |
| ... | ... |

> 🧭 **Root inside does NOT automatically mean root on the host.** This is one of the most important security features of containers. Without user namespaces, a root user inside a container is still UID 0 on the host and can potentially escape. With user namespaces, root inside is mapped to a non-root user outside.

### 📝 Docker and User Namespaces

```bash
# Enable user namespace remapping in Docker
manishbishwakarma@fedora:~$ sudo vim /etc/docker/daemon.json
{
  "userns-remap": "default"
}

# Restart Docker
manishbishwakarma@fedora:~$ sudo systemctl restart docker

# Now containers run with mapped UIDs
manishbishwakarma@fedora:~$ docker run -it alpine sh
/ # id
uid=0(root) gid=0(root) groups=0(root)
# But on the host, this process is actually UID 100000+
```

---

## 9️⃣ CGROUP Namespace & TIME Namespace

### 📊 CGROUP Namespace (Linux 4.6, 2016)

Isolates the **cgroup hierarchy view**. Without it, a process inside a container could see the host's entire cgroup hierarchy. With it, the container only sees its own cgroup subtree.

### 📊 TIME Namespace (Linux 5.6, 2020)

The newest namespace. Isolates:
- **Monotonic clock** — used for measuring elapsed time
- **Boot time** — when the system "started" from the container's perspective

This is useful for containers that are **checkpointed and restored** (like CRIU) — the restored container can have a different boot time than the host.

> 💡 These two are newer and more specialized. They appear in advanced container setups and are not needed to understand the core concept.

---

## 🔟 The Three Syscalls — How Namespaces Are Created

Linux provides three system calls for working with namespaces:

![Three Syscalls for Namespaces](./namespaces-images/08-three-syscalls.png)

### 📋 The Three Syscalls

| Syscall | What it does | When to use |
|---|---|---|
| **`clone()`** | Creates a **new process** in a **new namespace** | Starting a new container |
| **`unshare()`** | Moves the **current process** into a **new namespace** | Isolating yourself |
| **`setns()`** | Joins an **existing namespace** | `docker exec` (entering a running container) |

```mermaid
flowchart TD
    A["clone()"] --> A1["New process + new namespace<br/>Used by: container runtime starting a container"]
    B["unshare()"] --> B1["Same process, new namespace<br/>Used by: unshare command (manual isolation)"]
    C["setns()"] --> C1["Same process, existing namespace<br/>Used by: docker exec (entering a container)"]

    D["Example: unshare --pid --uts --net --mount --fork bash"] --> E["Creates new PID, UTS, NET, MOUNT namespaces<br/>and runs bash as PID 1 inside them"]

    F["Example: docker exec -it container sh"] --> G["Uses setns() to join the container's<br/>existing namespaces and run sh inside"]

    style A fill:#4ecdc4,color:#fff
    style B fill:#81c784,color:#000
    style C fill:#f9a825,color:#000
```

### 📝 Inspecting Namespaces

Every process has namespace symlinks in `/proc/<pid>/ns/`:

```bash
# See your current namespaces
manishbishwakarma@fedora:~$ ls -l /proc/self/ns/
lrwxrwxrwx  cgroup -> cgroup:[4026531835]
lrwxrwxrwx  ipc -> ipc:[4026531839]
lrwxrwxrwx  mnt -> mnt:[4026531840]
lrwxrwxrwx  net -> net:[4026531992]
lrwxrwxrwx  pid -> pid:[4026531836]
lrwxrwxrwx  time -> time:[4026531834]
lrwxrwxrwx  user -> user:[4026531837]
lrwxrwxrwx  uts -> uts:[4026531838]

# Each number in brackets is the kernel namespace ID
# Processes sharing the same ID are in the same namespace
```

> 🧭 **DevOps tip:** To check if two processes are in the same namespace, compare their `/proc/<pid>/ns/` symlinks. Same number = same namespace. Different number = isolated.

---

## 1️⃣1️⃣ Namespaces + Cgroups = Container

Namespaces answer one question: **"What am I allowed to see?"**

Now the second half: **cgroups**. If namespaces are about privacy, cgroups are about **fairness and limits**.

![Namespaces vs Cgroups](./namespaces-images/06-namespaces-vs-cgroups.png)

### 📊 The Container Recipe

```mermaid
flowchart TD
    A["Start a normal process"] --> B["Create new namespaces<br/>(PID, NET, MNT, UTS, IPC, USER)"]
    B --> C["Attach cgroups<br/>(CPU, memory, I/O limits)"]
    C --> D["Set up filesystem<br/>(mount namespace + overlayfs)"]
    D --> E["Set up networking<br/>(veth pair + IP assignment)"]
    E --> F["✅ That's a container!"]

    G["Docker/Podman/containerd<br/>= friendly front-end over these steps"] -.-> F

    style A fill:#4ecdc4,color:#fff
    style B fill:#bbdefb
    style C fill:#c8e6c9
    style F fill:#81c784,color:#000
    style G fill:#f9a825,color:#000
```

### 📋 What Each Piece Does

| Component | Question it answers | In plain terms |
|---|---|---|
| **Namespaces** | "What can I see?" | Separate views (privacy) |
| **Cgroups** | "How much can I use?" | A budget for CPU, memory and I/O |
| **Filesystem (overlayfs)** | "What files do I have?" | Each container's own file tree |
| **Container runtime** | "How do I package this?" | Packages the parts above |

> 🧭 **The one sentence:** **Namespaces hide, cgroups limit, containers combine both.**

### 📋 Cgroup Resource Limits (Docker Examples)

```bash
# Limit CPU to 0.5 cores
manishbishwakarma@fedora:~$ docker run -it --cpus=0.5 alpine

# Limit memory to 512MB
manishbishwakarma@fedora:~$ docker run -it --memory=512m alpine

# Combined CPU + memory limits
manishbishwakarma@fedora:~$ docker run -it --cpus=0.5 --memory=512m alpine

# CPU shares (relative weight)
manishbishwakarma@fedora:~$ docker run -it --cpu-shares=256 alpine

# Block I/O weight
manishbishwakarma@fedora:~$ docker run -it --blkio-weight=300 alpine
```

| Docker flag | Cgroup controller | What it limits |
|---|---|---|
| `--cpus=0.5` | CPU cgroup | Max 0.5 CPU cores |
| `--memory=512m` | Memory cgroup | Max 512MB RAM |
| `--cpu-shares=256` | CPU cgroup | Relative CPU weight |
| `--blkio-weight=300` | Block I/O cgroup | Disk I/O priority |

> 🧭 **Kubernetes parallel:** When someone says "give this pod 250 millicores and 512 megs," they're describing a **budget**. Linux enforces budgets through cgroups. Those Kubernetes numbers map to cgroup settings.

---

## 1️⃣2️⃣ Docker Translations

With namespaces and cgroups understood, the Docker terms map to these kernel features:

| Docker says | What it actually is |
|---|---|
| **"Port mapping"** (`-p 8080:80`) | Network namespace meeting the host network |
| **"Volume mount"** (`-v /data:/data`) | Carefully sharing a folder across mount views |
| **"Memory limit"** (`--memory=512m`) | A cgroup |
| **"CPU limit"** (`--cpus=0.5`) | A cgroup |
| **"Container hostname"** (`--hostname web1`) | A UTS namespace |
| **"Root in container ≠ root on host"** | User namespace mapping |
| **"Container has its own processes"** | PID namespace |
| **"Container has its own IP"** | Network namespace |

> 💡 Docker is a workflow wrapper around these kernel features.

---

## 1️⃣3️⃣ Are Containers as Safe as VMs?

```mermaid
flowchart TD
    A["Container vs VM Security"] --> B["Virtual Machine"]
    A --> C["Container"]

    B --> B1["Each VM has its OWN kernel"]
    B1 --> B2["Harder isolation boundary"]
    B2 --> B3["If one VM is compromised,<br/>others are safe (separate kernels)"]

    C --> C1["All containers SHARE the host kernel"]
    C1 --> C2["Weaker isolation boundary"]
    C2 --> C3["If kernel has a bug,<br/>wall between containers is weaker"]

    D["Security best practices"] --> E["Keep images updated"]
    D --> F["Don't run as root unless you must"]
    D --> G["Drop unnecessary capabilities"]
    D --> H["Use user namespaces"]
    D --> I["Limit resources with cgroups"]
    D --> J["Use seccomp to filter syscalls"]

    style B fill:#81c784,color:#000
    style C fill:#fff9c4
    style C3 fill:#ffcdd2
```

| | Virtual Machine | Container |
|---|---|---|
| **Isolation boundary** | **Hard** — each VM has its own kernel | **Softer** — shared kernel |
| **If compromised** | Attacker gets one VM's kernel | Attacker may reach host kernel |
| **Startup speed** | Slow (boots full OS) | Fast (starts a process) |
| **Resource overhead** | High (full OS per VM) | Low (shared kernel) |
| **Density** | Fewer VMs per machine | Many containers per machine |

> 🧭 **The trade-off:** Shared kernel means **shared fate** at the deepest layer. That's why security still matters: keep images updated, don't run as root unless you must, drop unnecessary permissions, use user namespaces when you can, limit resources, share only the files and devices you intend to share.

---

## 1️⃣4️⃣ Extra Security: Capabilities & Seccomp

Namespaces and cgroups are the **main mechanisms**. Two more security features add further restrictions:

### 📊 Capabilities

Linux capabilities break the old all-powerful root model into **smaller permissions**:

| Capability | What it allows |
|---|---|
| `CAP_NET_BIND_SERVICE` | Bind to ports below 1024 |
| `CAP_SYS_ADMIN` | Broad admin powers |
| `CAP_CHOWN` | Change file ownership |
| `CAP_KILL` | Signal processes owned by others |
| `CAP_NET_RAW` | Use raw sockets (ping) |

```bash
# Drop ALL capabilities and add only what you need
manishbishwakarma@fedora:~$ docker run -it --cap-drop=ALL --cap-add=NET_BIND_SERVICE alpine
```

> Binding a low port needs one capability, not the full set of root's powers.

### 📊 Seccomp

**Seccomp** (Secure Computing Mode) can filter **which system calls** a process is allowed to make. Fewer allowed system calls means a smaller attack surface.

```bash
# Docker uses a default seccomp profile that blocks ~44 dangerous syscalls
# You can customize it:
manishbishwakarma@fedora:~$ docker run -it --security-opt seccomp=/path/to/profile.json alpine
```

> Namespaces and cgroups are the main mechanisms. Capabilities and seccomp add restrictions on top of them.

---

## 1️⃣5️⃣ Myth Busting

| Myth | Reality |
|---|---|
| **"Containers are tiny virtual machines"** | ❌ No — they're isolated processes with shared kernels |
| **"If it's in a container, it's fully safe"** | ❌ No — configuration and kernel security still matter |
| **"Docker is the isolation"** | ❌ No — Linux namespaces and cgroups are the isolation. Docker is the workflow |
| **"You only need this at huge companies"** | ❌ No — even a personal project gets cleaner with containers |
| **"Docker invented containers"** | ❌ No — LXC (2008) used the same kernel features years before Docker (2013) |


---

## 1️⃣6️⃣ Namespaces Beyond Containers

Are namespaces only for containers? **No.** Linux uses them for lots of things:

| Use case | Namespace used |
|---|---|
| **VPN tools** (WireGuard, OpenVPN) | Network namespace |
| **Testing tools** (isolating processes) | PID, mount namespaces |
| **systemd service management** | Cgroups (heavily) |
| **Browser sandboxing** | PID, network namespaces |
| **Build tools** (clean environments) | Mount namespace |

> 💡 On a modern Linux desktop or server, cgroups already shape what services can consume, even when Docker is not involved.

---

## 🧾 Summary

| Concept | One-line takeaway |
|---|---|
| **Namespaces** | Kernel feature that gives a process its own private view of system resources. |
| **Cgroups** | Kernel feature that limits how much CPU/memory/I/O a process can use. |
| **Container = namespaces + cgroups** | Namespaces hide (privacy). Cgroups limit (budget). Containers combine both. |
| **PID namespace** | Isolates process IDs. Container sees only its own processes (starts at PID 1). |
| **NET namespace** | Isolates network stack. Container has own interfaces, IP, routes, ports. |
| **MNT namespace** | Isolates mount points. Container has own filesystem view. Stronger than chroot. |
| **UTS namespace** | Isolates hostname and domain name. Each container can have its own hostname. |
| **IPC namespace** | Isolates inter-process communication (shared memory, semaphores, message queues). |
| **USER namespace** | Isolates user/group IDs. Root inside container = unprivileged user on host. |
| **CGROUP namespace** | Isolates cgroup hierarchy view (Linux 4.6, 2016). |
| **TIME namespace** | Isolates monotonic and boot time clocks (Linux 5.6, 2020). |
| **`clone()`** | Syscall: creates a new process in a new namespace. Used by container runtimes. |
| **`unshare()`** | Syscall: moves the current process into a new namespace. Used by `unshare` command. |
| **`setns()`** | Syscall: joins an existing namespace. Used by `docker exec`. |
| **`/proc/<pid>/ns/`** | Symlinks showing namespace IDs. Same number = same namespace. |
| **8 namespace types** | PID, NET, MNT, UTS, IPC, USER, CGROUP, TIME. |
| **Docker uses 6 by default** | PID, NET, MNT, UTS, IPC, USER. |
| **Port mapping (`-p`)** | Network namespace meeting host network. |
| **Volume mount (`-v`)** | Sharing a folder across mount namespace views. |
| **`--memory` / `--cpus`** | Cgroup limits (not namespace features). |
| **`--hostname`** | UTS namespace (container gets own hostname). |
| **Root inside ≠ root outside** | User namespace UID mapping (root inside = unprivileged on host). |
| **Container vs VM** | VM = own kernel (hard isolation). Container = shared kernel (softer isolation). |
| **Capabilities** | Break root's power into smaller permissions. Docker drops most by default. |
| **Seccomp** | Filters which system calls a process can make. Smaller attack surface. |
| **Docker didn't invent isolation** | Linux namespaces (2002+) and cgroups (2007+) existed before Docker (2013). LXC (2008) used them first. |
| **Docker's contribution** | Packaged the workflow so everyday developers could use containers without kernel expertise. |
| **Beyond containers** | Namespaces/cgroups used by systemd, VPNs, browsers, testing tools — not just Docker. |
| **Kubernetes resource requests** | "250 millicores and 512 megs" = cgroup settings. |
| **DevOps relevance** | Understanding namespaces = understanding the foundation of all container technology. A container is a normal Linux process with namespaces and cgroups applied. |

---