# Understanding Linux Containers by Building Them From Scratch

## A Learning Journey Beyond Docker Commands

After my previous learning update, I had to pause my regular DevOps learning schedule and public updates because of academic responsibilities.

However, I didn't completely stop learning.

During this period, I continued exploring Linux, and one of the most interesting topics I studied was [**Linux Containerization**](../../notes/linux/16-linux-container-from-scratch/3-hands-on-linux-container.md).

Instead of jumping directly into Docker commands, I wanted to understand a more fundamental question:

**What exactly is a container, and what happens underneath when we create one?**

I decided to explore the Linux kernel features that make containers possible and implement those concepts myself.

---

## 1. Understanding the Foundation of Containers

Before working with Docker, I wanted to understand the difference between virtual machines and containers.

I explored:

- How virtual machines virtualize hardware and run their own guest operating systems.
- How containers use the host Linux kernel.
- Why containers are essentially isolated Linux processes rather than lightweight virtual machines.
- Why filesystem isolation, process isolation, and resource limits matter.
- How Docker automates Linux kernel features instead of inventing container isolation itself.

This led me to three important Linux concepts.

### [`chroot`](../../notes/linux/16-linux-container-from-scratch/1-chroot.md) — Filesystem Isolation

I explored how `chroot` changes the apparent root directory of a process.

I learned:
- What the root directory and root user actually mean.
- How `chroot` works.
- Why an empty directory cannot run a shell.
- How to create a working chroot environment with the required binaries and libraries.
- Practical use cases such as system recovery, clean build environments, and SFTP isolation.
- Why `chroot` alone is not a security boundary against root.

### [`Linux Namespaces`](../../notes/linux/16-linux-container-from-scratch/2-namespaces.md) — Isolation

I explored how namespaces give processes separate views of system resources.

I studied all eight Linux namespace types:

- PID
- NET
- MNT
- UTS
- IPC
- USER
- CGROUP
- TIME

I also explored the important system calls:

- `clone()`
- `unshare()`
- `setns()`

### Cgroups — Resource Control

Namespaces control what a process can see, while cgroups control how much of certain resources it can use.

I explored cgroup v2 and its resource controllers, including process/task limits and how these limits are applied.

---

## 2. [`Building a Linux Container From Scratch`](../../notes/linux/16-linux-container-from-scratch/3-hands-on-linux-container.md)

After understanding the concepts individually, I wanted to combine them.

So I built a working Linux container manually, without using Docker or Kubernetes.

I used Linux commands and kernel features such as:

- `unshare`
- `chroot`
- `mount`
- `ip link`
- `veth` pairs
- `tmpfs`
- cgroups

The hands-on implementation covered:

- Creating isolated PID, UTS, network, and mount namespaces.
- Setting an isolated hostname.
- Creating filesystem isolation.
- Mounting a private `/proc`.
- Configuring container networking with virtual Ethernet pairs.
- Establishing container-to-host connectivity.
- Exploring how cgroups enforce resource limits.

This helped me connect the individual concepts and understand the manual steps behind container creation.

---

## 3. Taking It Further — [`Building a Container in Go`](../../projects/go-infra-projects/building-container-from-scratch-in-go/README.md)

After building a container manually, I became curious about something:

**What if I could implement these same Linux concepts programmatically using Go?**

That curiosity led me to build another project: `go-containers-from-scratch`.

The goal was to understand how a program can orchestrate Linux kernel features to turn a normal process into an isolated container process.

### What I implemented

- UTS namespace for hostname isolation.
- PID namespace for process isolation.
- Mount namespace for mount isolation.
- `chroot` to change the process's root filesystem.
- A private `/proc` filesystem.
- cgroup v2 with a `pids.max` limit of 20 tasks.
- Explicit cleanup and exit-code propagation.

### One important concept: The Re-exec Pattern

One of the most interesting parts was understanding why the program needs to execute itself again.

The Go program uses `/proc/self/exe` to start a second copy of itself inside the newly created namespaces.

The first process acts as the launcher, while the second process performs the container setup from inside those namespaces before starting the requested command.

This helped me understand the relationship between process creation, namespace creation, and container initialization much more clearly.

I also explored how PID 1 behaves inside a PID namespace, how mount propagation can affect the host, and how cgroup limits can prevent excessive process creation.

### Verification

The project includes checks for isolation behavior, exit codes, and cleanup. Its optional fork-bomb test verifies the process limit before running the test.

The documented verification completed with 39 passing checks on Fedora 45.

**A note about scope:** This is an educational container runtime, not a production-ready replacement for Docker. It currently shares the host network and has other deliberate limitations.

---

## 4. What I Took Away

This learning experience changed how I look at containerization.

I now have a clearer understanding that:

- A container is fundamentally a Linux process with isolation applied.
- `chroot` handles filesystem visibility.
- Namespaces provide isolated views of system resources.
- Cgroups enforce resource limits.
- Docker automates the orchestration of these underlying features.
- Understanding the kernel-level behavior makes container troubleshooting much more meaningful.

Most importantly, I learned the value of going beyond the commands and understanding what happens underneath.

---

## Resources and Projects

**Linux Container From Scratch — Notes and Hands-on Learning**

[`notes/linux/16-linux-container-from-scratch/`](../../notes/linux/16-linux-container-from-scratch/3-hands-on-linux-container.md)

**Go Container From Scratch**

[`go-containers-from-scratch`](https://github.com/Manish-Bishwakarma/container-from-scratch)
---
