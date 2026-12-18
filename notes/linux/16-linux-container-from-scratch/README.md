# Linux Container From Scratch — The Evolution of Isolation

> **Goal:** Follow the complete story of how Linux isolation evolved — from `chroot` in 1979 (filesystem isolation only), through namespaces and cgroups (full system isolation + resource limits), to building a working container from scratch using only raw Linux commands. By the end, the steps Docker automates under the hood are clear.

---

## 📍 The Story Behind Containers

Most DevOps engineers use Docker daily without understanding what it actually *does*. **Docker doesn't create containers — Linux does.** Docker just automates the creation of kernel features that have existed for decades.

This 3-chapter series traces the complete evolution — from the earliest isolation primitive in 1979 to the modern container runtime — and then puts it all into practice by building a container **manually**, with no Docker, no Kubernetes, just raw Linux commands.

```mermaid
flowchart LR
    A["1979<br/>chroot"] --> B["2002-2007<br/>namespaces + cgroups"]
    B --> C["2008<br/>LXC"]
    C --> D["2013<br/>Docker"]
    D --> E["Today<br/>You build it from scratch"]

    F["Chapter 1<br/>chroot"] -.-> A
    G["Chapter 2<br/>namespaces & cgroups"] -.-> B
    H["Chapter 3<br/>hands-on container"] -.-> E

    style A fill:#ff6b6b,color:#fff
    style B fill:#f9a825,color:#000
    style D fill:#4ecdc4,color:#fff
    style E fill:#81c784,color:#000
    style F fill:#ffcdd2
    style G fill:#fff9c4
    style H fill:#c8e6c9
```

The commands `docker run`, `docker exec` and `docker ps` are wrappers around the kernel features covered in these three chapters.

> **Takeaway:** Understanding this evolution is the difference between *using* containers and *understanding* containers. When something breaks in production (a container can't reach the network, a process is using too much memory, a filesystem looks wrong), knowing what happens under the hood makes the fix faster. Without that knowledge, the usual fix is a restart.

---

## 🧩 The Three Chapters

### 📜 Chapter 1: chroot — The Great-Grandparent of Containers

**`chroot` (change root)** is the 1979 Unix feature that started the isolation story. It changes the apparent root directory for a process — trapping it inside a folder where it can only see what you put there. It is used for rescuing broken systems, building software cleanly, and locking down SFTP users. But it's **not** a security feature against root — and it only isolates the filesystem, nothing else.

This chapter covers:
- The two meanings of "root" (directory vs. user vs. home folder)
- The root user (UID 0) and capabilities
- How `chroot` works and why it fails on empty folders
- Building a chroot environment (binaries + libraries with `ldd`)
- 4 real-world use cases (system rescue, build environments, SFTP lockdown, service isolation)
- Why chroot is NOT a security feature (root can escape)
- The evolution from chroot to containers

→ **Read Chapter 1:** [`1-chroot.md`](./1-chroot.md)

### 🔐 Chapter 2: Namespaces — How Linux Isolates Everything

**Namespaces** are the kernel feature that gives each container its own private view of the system. If `chroot` was the first answer (isolate the filesystem), namespaces are the complete answer (isolate *everything*). Combined with **cgroups** (resource limits), they're the foundation of all modern container technology.

This chapter covers:
- All 8 namespace types (PID, NET, MNT, UTS, IPC, USER, CGROUP, TIME)
- The three syscalls (`clone`/`unshare`/`setns`)
- How each namespace isolates a different resource (with diagrams)
- Docker translations (what each Docker flag maps to)
- Container vs. VM security
- Capabilities and seccomp (extra security locks)


→ **Read Chapter 2:** [`2-namespaces.md`](./2-namespaces.md)

### 🔧 Chapter 3: Hands-On — Building a Linux Container From Scratch

This is where theory becomes practice. A working container is built **manually** — no Docker, no Kubernetes, just `unshare`, `ip link`, `mount`, and `curl`. By the end, isolated PID/UTS/net/mount namespaces have been created, virtual networking has been wired up with veth pairs, a tmpfs filesystem has been mounted, and container-to-host connectivity has been debugged.

This chapter covers:
- The three building blocks (chroot + namespaces + cgroups)
- Creating a container with `unshare --pid --uts --net --mount --fork --mount-proc`
- PID isolation (container sees only PID 1)
- Hostname isolation (UTS namespace)
- Container networking with veth pairs
- Filesystem isolation (mount namespace + tmpfs)
- Debugging container-to-service connectivity
- What Docker automates (the 8 manual steps mapped to `docker run`)
- Fedora vs. Ubuntu command reference

→ **Read Chapter 3:** [`3-hands-on-linux-container.md`](./3-hands-on-linux-container.md)

---

## 🔗 How the Chapters Connect

Each chapter builds on the previous one. Chapter 1 introduces the *idea* of isolation. Chapter 2 expands it to *everything*. Chapter 3 *puts it all into practice*.

```mermaid
flowchart TD
    subgraph Ch1["Chapter 1: chroot"]
        A["1979: Change the root directory"] --> B["Isolates: filesystem ONLY"]
        B --> C["Limitation: root can escape<br/>no process/network/hostname isolation"]
    end

    subgraph Ch2["Chapter 2: Namespaces"]
        D["2002+: Isolate EVERYTHING"] --> E["PID, NET, MNT, UTS, IPC, USER<br/>+ cgroups for resource limits"]
        E --> F["Now: process, network, hostname,<br/>identity, AND resources are isolated"]
    end

    subgraph Ch3["Chapter 3: Hands-On"]
        G["Build it yourself"] --> H["unshare + veth pair + tmpfs<br/>+ curl connectivity test"]
        H --> I["See exactly what Docker automates<br/>under the hood"]
    end

    C -->|"engineers said:<br/>'what if we isolate more?'"| D
    F -->|"now put it into practice"| G

    J["Same core idea across all 3:<br/>change where the world begins<br/>for a process"] -.-> A
    J -.-> D
    J -.-> G

    style A fill:#ff6b6b,color:#fff
    style D fill:#f9a825,color:#000
    style G fill:#4ecdc4,color:#fff
    style I fill:#81c784,color:#000
    style J fill:#bbdefb
```

### 📊 What Each Chapter Adds

| | Chapter 1: chroot | Chapter 2: namespaces | Chapter 3: hands-on |
|---|---|---|---|
| **What it isolates** | Filesystem only | Everything (PID, NET, MNT, UTS, IPC, USER) + cgroup limits | All of it — in practice |
| **Year** | 1979 | 2002–2020 | Today (built by hand) |
| **Security** | ❌ Root can escape | ✅ Strong isolation (especially with user namespaces) | ✅ Same as chapter 2 |
| **Docker parallel** | `chroot` = `pivot_root` ancestor | Namespaces = what Docker creates | `docker run` = automates all of this |
| **Key command** | `chroot /jail /bin/bash` | `unshare --pid --uts --net --mount` | `unshare` + `ip link` + `mount` + `curl` |

---

## 📚 Reading Order

| # | Chapter | What it covers |
|---|---|---|
| 1 | [`1-chroot.md`](./1-chroot.md) | The 1979 origin of isolation — chroot, the root user, capabilities, why chroot alone isn't enough |
| 2 | [`2-namespaces.md`](./2-namespaces.md) | All 8 namespace types, the three syscalls, how namespaces + cgroups create containers (with diagrams) |
| 3 | [`3-hands-on-linux-container.md`](./3-hands-on-linux-container.md) | Build a container manually — unshare, veth networking, tmpfs, connectivity debugging |

Read in order, because each chapter builds on the previous one. By Chapter 3, the steps behind `docker run` are visible.

---

## 🎯 Outcomes of This Series

```mermaid
mindmap
  root((After This Series))
    Understand
      What Docker actually does
      Why containers are not VMs
      How isolation really works
      The 1979-to-Docker evolution
    Debug
      Container networking issues
      Filesystem visibility problems
      Process isolation behavior
      Resource limit violations
    Build
      A container from scratch
      Isolated environments manually
      Custom namespace setups
      chroot jails for SFTP
    Explain
      Namespaces vs cgroups
      Why root in container ≠ root on host
      How port mapping works
      What docker run automates
```

---

## 🧾 Summary

| Concept | One-line takeaway |
|---|---|
| **This series** | The complete story of Linux container isolation — from 1979's chroot to building a container from scratch. |
| **Chapter 1 (chroot)** | The original 1979 isolation — changes the root directory. Filesystem only, root can escape, not a security feature. |
| **Chapter 2 (namespaces)** | The modern answer — isolates everything (PID, NET, MNT, UTS, IPC, USER) + cgroups for resource limits. |
| **Chapter 3 (hands-on)** | Build a container manually with unshare + veth + tmpfs. See exactly what Docker automates. |
| **Common idea** | Same core idea across 40+ years: change where the world begins for a process. |
| **Docker's role** | Docker didn't invent isolation — it packaged the workflow so everyday developers could use it. |
| **DevOps relevance** | Understanding this evolution helps with debugging containers at the kernel level, not only through Docker. |

---