# 🐳 Docker Learning Journey: Container-Fundamentals

> **Goal:** Master Docker from first principles — understand what a container is at the kernel level, why containerization replaced traditional deployment, and how every `docker run` flag maps to a Linux kernel feature.

---

## 🧩 Chapters

### 📗 01 — Container Fundamentals

The "why" before the "how." No Docker internals — just the concepts that make containerization the foundation of modern deployment.

| Note | What it covers |
|---|---|
| [`1-why-containers.md`](../01-container-fundamentals/1-why-containers.md) | The deployment problem ("works on my machine"), the evolution from bare metal → VMs → public cloud → containers, traditional vs modern deployment, the three-step containerization workflow (manifest → image → container) |
| [`2-vm-vs-containers.md`](../01-container-fundamentals/2-vm-vs-containers.md) | Hardware-level vs OS-level virtualization, hypervisor types, the weight difference (400 MB guest OS vs 15 MB app), machine isolation vs process isolation, Docker Engine internals, image layering, volumes, when to use each technology |
| [`3-crafting-container-from-scratch.md`](../01-container-fundamentals/3-crafting-container-from-scratch.md) | The hands-on assembly: chroot jail → `unshare` namespaces → cgroup limits → fork bomb prevention. The full lab with Fedora commands and the bridge to the Linux foundation chapter |

---

## 🔗 The Bridge to Linux

Chapter `3-crafting-container-from-scratch.md` is the hinge between the two tracks. The Linux foundation chapter (16) explains the kernel features. This chapter assembles them into a container by hand — then everything Docker does maps onto those steps:

```mermaid
flowchart LR
    A["chroot<br>(Linux ch. 1)"] -->|"automated by"| B["docker run<br>filesystem: overlayfs layers"]
    C["unshare namespaces<br>(Linux ch. 2)"] -->|"automated by"| D["docker run<br>per-container isolation"]
    E["cgroups<br>(Linux ch. 3)"] -->|"automated by"| F["docker run<br>--memory --cpus --pids-limit"]

    B & D & F --> G["A running container"]

    style A fill:#bbdefb
    style C fill:#c8e6c9
    style E fill:#fff9c4
    style G fill:#4ecdc4,color:#fff
```

---

## 📚 Reading Order

| Order | Note |
|---|---|
| 1 | [Why Containers Exist](../01-container-fundamentals/1-why-containers.md) |
| 2 | [VMs vs Containers](../01-container-fundamentals/2-vm-vs-containers.md) |
| 3 | [Crafting a Container From Scratch](../01-container-fundamentals/3-crafting-container-from-scratch.md) |
| — | [Linux foundation: container from scratch](../../../linux/16-linux-container-from-scratch/README.md) |

---

## 🧾 Summary

| Concept | One-line takeaway |
|---|---|
| **Foundation** | `notes/linux/16-linux-container-from-scratch/` — chroot, namespaces, cgroups, hands-on unshare lab. |
| **01-container-fundamentals** | The "why": deployment evolution, VM vs container architecture, and the hands-on assembly. |
| **Kernel features behind Docker** | chroot (filesystem), namespaces (isolation), cgroups (limits). |
| **Containerization workflow** | Dockerfile (manifest) → `docker build` (image) → `docker run` (container). |
