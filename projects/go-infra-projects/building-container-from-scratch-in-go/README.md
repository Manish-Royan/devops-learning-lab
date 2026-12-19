# Project: Building a Container From Scratch in Go

> **Goal:** Understand what a container *really* is by building a container runtime myself, in Go. Take the three primitives I learned by hand (`chroot`, namespaces, cgroups) and implement them as a ~200-line program: a UTS, PID and mount namespace, a `chroot` into a real root filesystem, a private `/proc`, and a cgroup v2 process limit. Master the one idea that makes it all work (the re-exec pattern), every syscall and kernel flag involved, the ordering constraints that decide whether it works, and why a fork bomb inside the container cannot hurt the host.

---

## 📍 From "I Can Do It By Hand" to "I Can Do It In Code"

In the previous [`chapter`](../../../notes/linux/16-linux-container-from-scratch/3-hands-on-linux-container.md) I built a container manually. I typed `unshare`, `ip link`, `mount`, `chroot`. It worked, and I understood *what* each command did. But a shell hides the part I cared about most: **the order things happen in, and who does them.** When you type `unshare ... bash`, something `forks`, something `clones`, something `execs`, and you never see it.

So I asked a harder question: **what is the smallest program that turns a normal process into a container?** I wrote one in Go. It's about 200 lines, uses nothing outside the *`standard library`*, and every line that matters is a call to the Linux kernel.

```mermaid
flowchart TD
    A["🐳 docker run image cmd"] --> B["A normal Linux process"]
    G["🛠️ sudo ./containers-from-scratch run cmd"] --> B

    B --> C["chroot<br/>what FILES it sees"]
    B --> D["Namespaces<br/>what SYSTEM RESOURCES it sees"]
    B --> E["cgroups<br/>how MUCH it can use"]

    C --> F["📦 'a container'"]
    D --> F
    E --> F

    style A fill:#4ecdc4,color:#fff
    style G fill:#f9a825,color:#000
    style B fill:#bbdefb
    style C fill:#bbdefb
    style D fill:#c8e6c9
    style E fill:#fff9c4
    style F fill:#ff6b6b,color:#fff
```

The two top boxes do the same thing. `docker run` is a polished tool; mine is a 200-line program with one rootfs directory instead of an image. Underneath, both are just a process and three kernel features.

> 🧭 **The DevOps insight:** Once you've written the syscalls yourself, `docker run` stops being magic. `--hostname`, `--pids-limit`, "why is my container PID 1 ignoring SIGTERM": every one of those maps to a line you can point at.

---

## 1️⃣ The Learning Path: Three Primitives, One Question

Each primitive answers a different question, and each arrived in a different decade.

```mermaid
flowchart LR
    A["1979<br/>chroot<br/>Unix V7"] --> B["2002 and later<br/>namespaces<br/>Linux kernel"]
    B --> C["2007<br/>cgroups<br/>Linux kernel"]
    C --> D["❓ How do these three<br/>combine into a<br/>'container'?"]
    D --> E["🛠️ Build one in Go<br/>to find out"]

    style A fill:#bbdefb
    style B fill:#c8e6c9
    style C fill:#fff9c4
    style D fill:#ffcdd2
    style E fill:#f9a825,color:#000
```

| Primitive | Arrived | The question it answers | Where I learned it |
|---|---|---|---|
| **chroot** | 1979 | *Which files can the process see?* | [chroot.md](../../../notes/linux/16-linux-container-from-scratch/1-chroot.md) |
| **Namespaces** | 2002+ | *What system resources can it see (hostname, processes, mounts)?* | [namespaces.md](../../../notes/linux/16-linux-container-from-scratch/namespaces.md) |
| **Cgroups** | 2007 | *How much can it use?* | [the by-hand container chapter](../../../notes/linux/16-linux-container-from-scratch/3-hands-on-linux-container.md) |

I learned them one at a time, each on its own. The question I couldn't answer from the notes alone was the combination: **in what order do you apply them, and which process applies them?** Building the program is how I found out.

### 🔬 What changes when you go from `unshare` to code

| | By hand (`unshare`) | In Go (this chapter) |
|---|---|---|
| **Creating namespaces** | `unshare --pid --uts --net --mount --fork --mount-proc bash` | `Cloneflags: CLONE_NEWUTS \| CLONE_NEWPID \| CLONE_NEWNS` |
| **Who becomes PID 1** | `bash` (because of `--fork`) | my own Go binary, not the shell |
| **Hostname** | typed `hostname container` inside | `Sethostname()` called before the command starts |
| **Filesystem** | `chroot` typed in a shell | `Chroot()` + `Chdir("/")` |
| **Resource limit** | `echo` into cgroup files | `os.WriteFile()` to `pids.max` and `cgroup.procs` |
| **Cleanup** | exit the shell, hope | explicit unmount, cgroup removal, exit-code propagation |
| **Networking** | veth pair, `ip` commands | *not in this chapter* (shares the host network) |

The row I want you to remember is "Who becomes PID 1". By hand, the shell is PID 1 and `echo $$` prints `1`. In my Go version it does not. That difference turned out to teach me more than anything else (section 9).

---

## 2️⃣ The Core Insight: A Container Is Not a Virtual Machine

Before writing code I wanted to be sure about one claim, because everything else rests on it: **a container is just a process on the host.**

```mermaid
flowchart TB
    subgraph VM["🖥️ Virtual machines"]
        direction TB
        V1["App A"] --> VK1["Guest kernel A"]
        V2["App B"] --> VK2["Guest kernel B"]
        VK1 --> HV["Hypervisor"]
        VK2 --> HV
        HV --> HW1["Hardware"]
    end

    subgraph CT["📦 Containers"]
        direction TB
        C1["App A<br/>namespaces + cgroups"] --> K["ONE shared host kernel"]
        C2["App B<br/>namespaces + cgroups"] --> K
        K --> HW2["Hardware"]
    end

    style VM fill:#ffcdd2
    style CT fill:#c8e6c9
    style K fill:#4ecdc4,color:#fff
    style HV fill:#f9a825,color:#000
```

| | Virtual machine | Container (this project) |
|---|---|---|
| **Kernel** | Its own guest kernel | The host's kernel, shared |
| **What is virtualized** | Hardware (CPU, RAM, disk) | Nothing: the kernel *filters what a process sees* |
| **Start-up cost** | Boot an operating system | Start a process |
| **Isolation strength** | Hard (separate kernels) | Softer (one shared kernel) |
| **How the host sees it** | One opaque VM process | Ordinary processes you can `ps` |

The last row is checkable. I ran `sleep 20` inside my container and, from a second terminal on the host, looked at the process list:

```text
49225 48186 sudo ./containers-from-scratch run sleep 20
49253 49225 sudo ./containers-from-scratch run sleep 20
49254 49253 ./containers-from-scratch run sleep 20
49260 49254 /proc/self/exe child sleep 20
49266 49260 sleep 20
```

That is the entire "container": five ordinary host processes in a parent/child chain (`sudo`, a second `sudo` process, then `run`, `child`, `sleep`). Nothing virtual. The only magic is that the kernel numbers two of them differently *inside* the container. The `NSpid` line in `/proc/<pid>/status` shows both numbers:

```text
host pid 49260: NSpid: 49260 1     ← the child: PID 49260 on the host, PID 1 inside
host pid 49266: NSpid: 49266 7     ← sleep: PID 49266 on the host, PID 7 inside
```

> 💡 **Key insight:** A process in a PID namespace has **one PID per namespace level**. The host sees `49260`; the process itself believes it is PID `1`. Same process, two names. That is all "PID isolation" is.

> 🧭 **The DevOps insight:** This is why `ps aux` on a Kubernetes node shows every container's processes as plain host processes, and why you can attach tools like `strace` to them from the host. The container boundary is a *view*, not a wall around separate hardware.

---
## 3️⃣ How Each Primitive Works (In the Container Use Case)

The two earlier notes cover these in full. Here I only tie each one to what my program needs from it.

### 🗂️ chroot: Change What `/` Means

`chroot(2)` changes the **root directory** of the calling process. After the call, every path lookup that starts with `/` starts at the directory I chose instead, and `..` at that new root stays at the root. The process can no longer *name* anything outside it.

```mermaid
flowchart LR
    subgraph HOST["🖥️ Host view of the filesystem"]
        direction TB
        H0["/"] --> H1["/home"]
        H0 --> H2["/etc"]
        H0 --> H3["/container-fs"]
        H3 --> H4["/container-fs/bin"]
        H3 --> H5["/container-fs/etc"]
        H3 --> H6["/container-fs/proc"]
    end

    subgraph CH["📦 After chroot into /container-fs"]
        direction TB
        C0["/"] --> C1["/bin"]
        C0 --> C2["/etc"]
        C0 --> C3["/proc"]
    end

    H3 ==>|"becomes /"| C0

    style HOST fill:#ffcdd2
    style CH fill:#c8e6c9
    style H3 fill:#f9a825,color:#000
    style C0 fill:#4ecdc4,color:#fff
```

Three facts I had to respect in code:

- **The directory must be a real root filesystem.** An empty folder is useless because there is no `/bin/bash` to run. I build mine once with `dnf5 --installroot` (the Fedora equivalent of `debootstrap` from the chroot notes), which installs `bash`, `coreutils`, `ps`, `hostname` and `mount` into `/container-fs`.
- **`chroot` does not move the working directory.** A process whose current directory is still outside the new root can reach outside through relative paths. So `chroot` is always paired with an immediate `chdir("/")`.
- **It is not a security boundary.** Root inside a chroot can escape. Real runtimes use `pivot_root` (out of scope here). My container runs as real root, so I treat `chroot` as *isolation of the view*, not a sandbox.

### 🏷️ UTS Namespace: A Private Hostname

"UTS" comes from the old `utsname` structure that `uname(2)` fills in. The namespace isolates two strings: the **hostname** and the NIS domain name. `CLONE_NEWUTS` makes the new process start in a fresh UTS namespace; `sethostname(2)` then changes the name *only inside it*.

```mermaid
flowchart TD
    K["🐧 One Linux kernel"] --> H["UTS namespace A<br/>(host)<br/>hostname = fedora"]
    K --> C["UTS namespace B<br/>(container)<br/>hostname = container"]

    H --> H1["hostname → fedora"]
    C --> C1["hostname → container"]
    C -.->|"sethostname('container')<br/>changes B only"| H1

    style K fill:#4ecdc4,color:#fff
    style H fill:#bbdefb
    style C fill:#c8e6c9
    style H1 fill:#bbdefb
    style C1 fill:#c8e6c9
```

The dotted line is the danger. If I called `Sethostname` **outside** the new namespace, I would rename my real machine. (Something very close to this happened to me once. See section 10.)

### 🔢 PID Namespace: A Private Process Tree

`CLONE_NEWPID` creates a new PID namespace. Three rules follow:

1. **The first process created in it is PID 1.** The process that *asked* for the namespace (`run`) is not moved; its child (`child`) becomes PID 1.
2. **Every process has one PID per namespace level it belongs to.** Inside it sees small numbers; the host sees large ones.
3. **When PID 1 exits, the kernel kills every other process in that namespace.** This is why exiting the shell ends the whole container, and why my fork bomb dies with it.

```mermaid
flowchart LR
    subgraph HOST["🖥️ Host PID namespace"]
        direction TB
        R["run<br/>host PID 49254"] --> CH["child<br/>host PID 49260"]
        CH --> S["sleep 20<br/>host PID 49266"]
    end

    subgraph CT["📦 Container PID namespace"]
        direction TB
        P1["child<br/>PID 1"] --> P7["sleep 20<br/>PID 7"]
    end

    CH -.->|"same process"| P1
    S -.->|"same process"| P7

    style HOST fill:#ffcdd2
    style CT fill:#c8e6c9
    style P1 fill:#4ecdc4,color:#fff
```

> 🧭 **The DevOps insight:** PID 1 is special. In a container it is your entrypoint, and Linux treats it differently: it must reap orphaned children, and signals like SIGTERM are ignored unless it installs a handler. My PID 1 is a Go program that only waits for *its own* child, so an orphaned grandchild would become a zombie. Real-world containers hit exactly this, which is why Docker has an `--init` flag.

### 🗺️ Mount Namespace: A Private Mount Table

`CLONE_NEWNS` creates a new **mount namespace**: a private copy of the host's mount table at that moment. (It's named `NEWNS`, not `NEWMNT`, because it was the very first namespace type, back when "the namespace" was the only one.) Mounts made inside afterwards should stay inside.

"Should" is the key word. Mounts have a **propagation type**. On a systemd host, `/` is **shared**: the new namespace's mounts stay in the same *peer group* as the host's, and a mount made in one can appear in the other. For a container that is a leak. The fix is one call:

```go
must("make / private", syscall.Mount("none", "/", "", syscall.MS_REC|syscall.MS_PRIVATE, ""))
```

- `MS_PRIVATE` means "this mount no longer shares mount and unmount events with any peer".
- `MS_REC` means "do that to every mount below `/` too" (recursive).
- It is the system-call form of the shell command `mount --make-rprivate /`.

```mermaid
flowchart TD
    subgraph HOST["🖥️ Host mount table"]
        direction TB
        H1["/ (shared)"] --> H2["/sys/fs/cgroup"]
        H1 --> H3["/home"]
    end

    subgraph CT["📦 Container mount table"]
        direction TB
        C1["/ (private)"] --> C2["/proc<br/>fresh procfs, container only"]
    end

    H1 ==>|"CLONE_NEWNS copies"| C1
    C2 -.->|"stays here<br/>because / is private"| X["❌ never appears on the host"]

    style HOST fill:#ffcdd2
    style CT fill:#c8e6c9
    style X fill:#fff9c4
```

The thing I mount inside is a fresh **`/proc`**. `ps` does not ask the kernel for processes directly; it reads `/proc`. A procfs shows the processes of the PID namespace of **whoever mounted it**. So mounting a new one from inside the container's PID namespace is what makes `ps` list only container processes.

### 📊 cgroup v2: A Budget for the Process

Namespaces decide what a process **sees**. Cgroups decide how much it can **use**. In cgroup v2 there is a single hierarchy, mounted as a filesystem at `/sys/fs/cgroup`. Four facts matter:

| Fact | How it shows up on my machine |
|---|---|
| The filesystem type is `cgroup2fs` | `stat -fc %T /sys/fs/cgroup` printed `cgroup2fs` |
| `mkdir` inside it **creates a cgroup** | The program creates `/sys/fs/cgroup/demo-container` |
| A controller's files (like `pids.max`) only appear in a child if the parent enables it in `cgroup.subtree_control` | `cat /sys/fs/cgroup/cgroup.subtree_control` printed `cpuset cpu io memory pids`, so `pids` was already on |
| Writing a PID to `cgroup.procs` **moves that process** (all its threads) into the cgroup | `cat /proc/self/cgroup` inside the container printed `0::/demo-container` |

I use one controller, **`pids`**, and its file `pids.max`. It limits how many **tasks** the cgroup may contain. A task is a process **or a thread**, which matters later.

```mermaid
flowchart LR
    ROOT["/sys/fs/cgroup<br/>(root cgroup)"] --> CG["demo-container<br/>pids.max = 20"]
    CG --> M1["child (PID 1)<br/>+ its Go threads"]
    CG --> M2["bash"]
    CG --> M3["anything bash starts"]
    M3 -.->|"fork() fails with EAGAIN<br/>once 20 tasks exist"| STOP["🛑 limit reached"]

    style ROOT fill:#bbdefb
    style CG fill:#fff9c4
    style STOP fill:#ff6b6b,color:#fff
```

> 💡 **Key insight:** The cgroup limit is enforced **at `fork()`**. Nothing is killed. The 21st task simply fails to be created, and the program that asked gets an error (`EAGAIN`, "Resource temporarily unavailable"). That is exactly what a fork bomb sees in section 9.

> 🧭 **The DevOps insight:** `docker run --pids-limit 20` and Kubernetes' kubelet `podPidsLimit` setting are this exact `pids.max` knob. A "CPU limit of 250m" in a Pod spec is the same idea with a different controller: a number written into a cgroup file.

---
## 4️⃣ The Tricky Part: Configuring a Namespace You Can't Yet Be Inside

This is the single idea that made everything click, so I'll go slowly.

I want to run a few setup steps **inside** the new namespaces (set the hostname, mount `/proc`, `chroot`) and only *then* start the user's command. But there is a chicken-and-egg problem:

- A namespace is created for a **new process**, at the moment that process is started.
- The process that asks for it (`run`) is **not** moved into it.
- Go's `exec.Cmd` can start a new *program* inside new namespaces, but it cannot run *my Go function* in the new process between "created" and "program starts".

So where can the setup code run?

```mermaid
flowchart TD
    A["❓ Where do I call Sethostname?"] --> B["Option 1: in run()<br/>BEFORE starting the command"]
    A --> C["Option 2: in run()<br/>AFTER cmd.Run() returns"]
    A --> D["Option 3: in a second process<br/>that starts INSIDE the namespaces"]

    B --> B1["❌ run() is still in the HOST's<br/>UTS namespace<br/>→ renames the real machine"]
    C --> C1["❌ cmd.Run() blocks until the command<br/>has already finished<br/>→ far too late"]
    D --> D1["✅ the program starts ITSELF<br/>→ the new copy runs my code<br/>inside the namespaces"]

    style B1 fill:#ffcdd2
    style C1 fill:#ffcdd2
    style D1 fill:#c8e6c9
    style D fill:#4ecdc4,color:#fff
```

Option 3 is the **re-exec pattern**. The program runs `/proc/self/exe`, a magic symlink that always points at the binary currently running, with one extra argument: `child`. The new copy starts inside the namespaces, sees `child`, and runs my setup code. Only then does it start the user's command.

### 🔑 The Key Diagram

```mermaid
flowchart TD
    U["👤 You type<br/>sudo ./containers-from-scratch run /bin/bash"] --> R

    subgraph HOSTNS["🖥️ Host namespaces"]
        R["<b>run</b><br/>the launcher<br/>(host PID, e.g. 49254)"]
    end

    R -->|"exec /proc/self/exe child /bin/bash<br/>with CLONE_NEWUTS, CLONE_NEWPID, CLONE_NEWNS"| C

    subgraph NEWNS["📦 NEW UTS + PID + mount namespaces"]
        C["<b>child</b><br/>container init, PID 1<br/>runs MY setup code"]
        C -->|"cgroup, hostname, private mounts,<br/>chroot, chdir, mount /proc"| C
        C -->|"fork/exec"| X["<b>/bin/bash</b><br/>the user's command"]
    end

    X -.->|"exits"| C
    C -.->|"exits with its status"| R

    style R fill:#f9a825,color:#000
    style C fill:#4ecdc4,color:#fff
    style X fill:#c8e6c9
    style HOSTNS fill:#ffcdd2
    style NEWNS fill:#e8f5e9
```

| | `run` | `child` |
|---|---|---|
| **Started by** | You (via `sudo`) | `run`, using `/proc/self/exe` |
| **Namespaces** | The host's | New UTS, PID and mount namespaces |
| **PID** | Large host number | **PID 1** inside, large number on the host |
| **Job** | Start `child`, wait, clean up the cgroup | Configure the container from the inside, then start the user's command |
| **Is it typed by hand?** | Yes | **Never**: outside a namespace its `Sethostname` would rename the host |
| **Ends when** | `child` exits | The user's command exits |

> 💡 **Key insight:** There are two Go processes and one Go program. `main()` looks at its first argument and becomes either the launcher (`run`) or the container's init (`child`). Same binary, two roles.

What surprised me is that the pattern is **visible**. Run the container and the program prints this twice:

```text
Running [/bin/bash]
Running [/bin/bash]
```

The first line is `run`. The second is `child`, a different process. It is the cheapest proof that the re-exec really happens.

> 🧭 **The DevOps insight:** Real container runtimes have the same shape. A short-lived "init" stage starts inside the new namespaces, finishes the setup, and then replaces itself with the workload. The reason is not style. It is that namespaces can only be configured from the inside.

---

## 5️⃣ The Go Implementation, Line by Line

The program is one file, `main.go`. I'll walk through it top to bottom. Every excerpt below is taken directly from the real source. (The complete file is in the appendix just before the summary.)

```mermaid
flowchart TD
    M["<b>main()</b><br/>dispatch on os.Args[1]"] -->|"run"| R["<b>run()</b><br/>launcher"]
    M -->|"child"| C["<b>child()</b><br/>container init"]
    M -->|"-h / --help"| H["print usage"]
    M -->|"anything else"| F["fatalUsage()<br/>exit 2"]

    R -->|"exec.Command + Cloneflags"| C
    R --> E["exitCode()"]

    C --> CG["<b>cg()</b><br/>cgroup v2"]
    C --> MU["must()<br/>name the failed step"]
    C --> E

    style M fill:#4ecdc4,color:#fff
    style R fill:#f9a825,color:#000
    style C fill:#c8e6c9
    style CG fill:#fff9c4
```

### 5.1 The constants: what the container is made of

```go
// rootfs is the directory the container will use as its "/".
// Create it once with: sudo ./setup-rootfs.sh
const rootfs = "/container-fs"

const containerHostname = "container"

// cgroupDir is the container's cgroup (v2 only). child() creates it and
// joins it; run() removes it after the container exits.
const (
	cgroupRoot = "/sys/fs/cgroup"
	cgroupDir  = cgroupRoot + "/demo-container"
)
```

| Constant | Role |
|---|---|
| `rootfs` | The container's "image": a plain directory that becomes `/` (built once by `setup-rootfs.sh`). |
| `containerHostname` | The hostname the container will see. |
| `cgroupRoot`, `cgroupDir` | Where the cgroup v2 filesystem is, and the one cgroup I create inside it. Both `run()` and `child()` need the path, so it is a constant. |

### 5.2 `main()`: dispatch

```go
func main() {
	if len(os.Args) < 2 {
		fatalUsage()
	}
	switch os.Args[1] {
	case "run":
		if len(os.Args) < 3 {
			fatalUsage()
		}
		run()
	case "child": // internal: started by "run", not meant to be typed
		if len(os.Args) < 3 {
			fatalUsage()
		}
		child()
	case "-h", "--help", "help":
		fmt.Print(usage)
	default:
		fatalUsage()
	}
}
```

- It reads **`os.Args[1]`** and picks a role. `run` and `child` both need a command to run, so each checks `len(os.Args) < 3` and prints usage instead of crashing with an index-out-of-range panic.
- `child` is marked internal in a comment because only `run` should ever start it.
- Any other input prints the usage text and exits with status **2**, the conventional "bad usage" code.

### 5.3 `run()`: the launcher

```go
// run re-executes this binary as "child" inside new UTS, PID and mount namespaces.
func run() {
	fmt.Printf("Running %v\n", os.Args[2:])

	// A previous run that was killed (Ctrl+C, kill -9) may have left its
	// cgroup behind. Removing it fails harmlessly if it is still in use.
	_ = os.Remove(cgroupDir)

	cmd := exec.Command("/proc/self/exe", append([]string{"child"}, os.Args[2:]...)...)
	cmd.Stdin = os.Stdin
	cmd.Stdout = os.Stdout
	cmd.Stderr = os.Stderr

	// CLONE_NEWUTS: new hostname namespace.
	// CLONE_NEWPID: new PID namespace; the child becomes PID 1 inside it.
	// CLONE_NEWNS:  new mount namespace, so our mounts are not the host's.
	// All need root (CAP_SYS_ADMIN).
	cmd.SysProcAttr = &syscall.SysProcAttr{
		Cloneflags: syscall.CLONE_NEWUTS | syscall.CLONE_NEWPID | syscall.CLONE_NEWNS,
	}

	err := cmd.Run()

	// The cgroup lives on the host and can only be removed once it is empty.
	// The child is a member of it, and after chroot cannot even see it, so
	// only this process, outside the container, can clean it up.
	if rerr := os.Remove(cgroupDir); rerr != nil && !os.IsNotExist(rerr) {
		fmt.Fprintln(os.Stderr, "warning: remove cgroup:", rerr)
	}
	os.Exit(exitCode(err))
}
```

| Statement | What it does | Why |
|---|---|---|
| `fmt.Printf("Running ...")` | Prints the first of the two `Running` lines. | Visible proof of the first process. |
| `_ = os.Remove(cgroupDir)` | Removes `/sys/fs/cgroup/demo-container` if it exists. | **Self-heal.** A previous run killed with Ctrl+C or `kill -9` may have left an empty cgroup behind. If a container is *using* it, the removal fails harmlessly. |
| `exec.Command("/proc/self/exe", append([]string{"child"}, os.Args[2:]...)...)` | Builds the command: *this binary* plus the arguments `child`, then the user's command and its arguments. | Builds it only. Nothing runs yet. |
| `cmd.Stdin`, `cmd.Stdout`, `cmd.Stderr` | Hands my terminal's file descriptors straight to the new process. | No copying, so the shell inside is fully interactive. |
| `Cloneflags: CLONE_NEWUTS \| CLONE_NEWPID \| CLONE_NEWNS` | Asks the kernel to create **three new namespaces** for the new process. | The whole point. Needs root (`CAP_SYS_ADMIN`). |
| `err := cmd.Run()` | Starts the child with those flags, then **waits** for it. | Go calls `clone(2)` with the flags, then `execve(2)`, then `wait4(2)`. |
| `os.Remove(cgroupDir)` | Removes the cgroup now that the container has exited. | Only `run` can do this (section 6). |
| `os.Exit(exitCode(err))` | Exits with the container command's own status. | `exit 3` inside gives `3` outside. |

### 5.4 `child()`: the container's init

```go
// child runs inside the new namespaces: configure the container, then
// start the user's command.
func child() {
	fmt.Printf("Running %v\n", os.Args[2:])

	// First, and before chroot: after chroot /sys/fs/cgroup is not visible.
	// Doing it first also fails fast, before anything else is changed.
	cg()

	// Must happen BEFORE the command starts: bash reads the hostname once at
	// startup. Safe here: we are in our own UTS namespace, so the host's
	// hostname is untouched.
	must("set hostname", syscall.Sethostname([]byte(containerHostname)))

	// Make every mount private BEFORE chroot and before we mount anything.
	// systemd hosts mark "/" as shared, so otherwise the /proc mount below
	// would propagate back into the host. After chroot "/" is no longer a
	// mount point, and this call would fail with EINVAL.
	must("make / private", syscall.Mount("none", "/", "", syscall.MS_REC|syscall.MS_PRIVATE, ""))

	// The container's root directory is now our rootfs. chroot does not move
	// the working directory, so chdir("/") is required, or we could still be
	// standing in a directory outside the new root.
	must("chroot "+rootfs+" (run setup-rootfs.sh?)", syscall.Chroot(rootfs))
	must("chdir /", syscall.Chdir("/"))

	// A fresh procfs, mounted from inside our PID namespace: ps now lists
	// only the container's processes.
	must("mount /proc (does "+rootfs+"/proc exist?)", syscall.Mount("proc", "/proc", "proc", 0, ""))

	cmd := exec.Command(os.Args[2], os.Args[3:]...)
	cmd.Stdin = os.Stdin
	cmd.Stdout = os.Stdout
	cmd.Stderr = os.Stderr
	// bash only sets $HOSTNAME when it is not already inherited, and sudo
	// passes the host's value along, so set it explicitly.
	cmd.Env = append(os.Environ(), "HOSTNAME="+containerHostname)

	// Keep the command's result instead of exiting: os.Exit skips defers and
	// would skip the cleanup below. We exit only after unmounting.
	err := cmd.Run()

	// Tidy-up. The mount namespace dies with us anyway; a failure here must
	// not hide the command's own exit status, so only warn.
	if uerr := syscall.Unmount("/proc", 0); uerr != nil {
		fmt.Fprintln(os.Stderr, "warning: unmount /proc:", uerr)
	}
	os.Exit(exitCode(err))
}
```

Reading it as a checklist:

| Step | Statement | What it does |
|---|---|---|
| 1 | `cg()` | Create the cgroup, set `pids.max`, and move *this process* into it. |
| 2 | `syscall.Sethostname(...)` | Set the hostname. Safe here because `child` is inside the new UTS namespace. |
| 3 | `syscall.Mount("none", "/", "", MS_REC\|MS_PRIVATE, "")` | Make every mount private so nothing I mount leaks to the host. |
| 4 | `syscall.Chroot(rootfs)` | Make `/container-fs` the root directory. |
| 5 | `syscall.Chdir("/")` | Move the working directory inside the new root. |
| 6 | `syscall.Mount("proc", "/proc", "proc", 0, "")` | Mount a fresh procfs that shows only this PID namespace. |
| 7 | `cmd.Env = ... "HOSTNAME=container"` | See the box below. |
| 8 | `err := cmd.Run()` | Start the user's command (an ordinary fork + exec) and wait for it. |
| 9 | `syscall.Unmount("/proc", 0)` | Tidy up. The namespace would be destroyed anyway, so a failure only **warns**. |
| 10 | `os.Exit(exitCode(err))` | Exit with the command's status. |

> 💡 **Key insight, step 7:** `bash` sets `$HOSTNAME` itself **only if it isn't already in the environment**, and `sudo` passes the host's value along. So my first container printed `fedora` for `echo $HOSTNAME` even though `hostname` correctly printed `container`. Setting the variable explicitly fixes it. It is a reminder that **`$HOSTNAME`, like the prompt, is not ground truth**. The `hostname` command asks the kernel.

Step 8 deserves a note: `child` does **not** call `os.Exit` straight after `cmd.Run()`. It keeps the result in `err`, unmounts, and only then exits, because `os.Exit` skips deferred functions and would skip the cleanup.

### 5.5 `cg()`: joining a cgroup v2

```go
// cg puts this process, and everything it starts later, into a cgroup that
// allows at most 20 tasks. Processes AND threads count, and the Go runtime
// already uses several threads, so the shell inside gets less than 20.
func cg() {
	// cgroup v2 has cgroup.controllers in its root. On a v1 host the mkdir
	// below would "work" on a plain tmpfs and silently limit nothing.
	_, err := os.Stat(filepath.Join(cgroupRoot, "cgroup.controllers"))
	must("cgroup v2 not found at "+cgroupRoot, err)

	if err := os.Mkdir(cgroupDir, 0755); err != nil && !os.IsExist(err) {
		must("create cgroup", err)
	}
	// Set the limit first, then join, so there is never a moment without it.
	// "permission denied" here as root means the pids controller is not
	// enabled in the parent's cgroup.subtree_control.
	must("set pids.max (is pids enabled in "+cgroupRoot+"/cgroup.subtree_control?)",
		os.WriteFile(filepath.Join(cgroupDir, "pids.max"), []byte("20"), 0700))
	// os.Getpid() is 1 here (our PID inside the new PID namespace). The
	// kernel reads PIDs written to cgroup.procs in the writer's namespace,
	// so "1" means "me". All our threads move together.
	must("join cgroup", os.WriteFile(filepath.Join(cgroupDir, "cgroup.procs"), []byte(strconv.Itoa(os.Getpid())), 0700))
}
```

| Statement | What it does |
|---|---|
| `os.Stat(".../cgroup.controllers")` | **Guard.** That file exists only at the root of cgroup v2. On a cgroup v1 host, `mkdir` below would "succeed" on a plain tmpfs and silently limit nothing, so I refuse to start instead. |
| `os.Mkdir(cgroupDir, 0755)` | In cgroupfs, `mkdir` **creates a cgroup**. "Already exists" is fine. |
| write `"20"` to `pids.max` | Set the limit: at most 20 tasks. |
| write the PID to `cgroup.procs` | Join the cgroup. All threads of the process move together. |

Two details I had to think about:

- **The order is limit first, then join**, so there is never a moment where the process is in the cgroup without a limit.
- **`os.Getpid()` returns `1` here.** That looks wrong: surely I'm joining with a host PID? But the kernel reads a PID written to `cgroup.procs` *in the writer's PID namespace*, where "1" means "me".

> 🧭 **The DevOps insight:** If `pids.max` fails with `permission denied` even as root, the **`pids` controller isn't enabled** in the parent's `cgroup.subtree_control`. It is a misleading message, not a permissions problem. On my Fedora 45 machine it was already enabled.

### 5.6 The three helpers

```go
func fatalUsage() {
	fmt.Fprint(os.Stderr, usage)
	os.Exit(2)
}

// must stops with a message naming the failed step (no stack trace).
func must(what string, err error) {
	if err != nil {
		fmt.Fprintf(os.Stderr, "error: %s: %v\n", what, err)
		os.Exit(1)
	}
}

// exitCode turns the command's result into our own exit status, so that
// `exit 3` inside the container gives 3 outside, with no Go stack trace.
func exitCode(err error) int {
	var ee *exec.ExitError
	switch {
	case err == nil:
		return 0
	case errors.As(err, &ee):
		// Killed by a signal: ExitCode() is -1. Shells report 128+signal.
		if ws, ok := ee.Sys().(syscall.WaitStatus); ok && ws.Signaled() {
			return 128 + int(ws.Signal())
		}
		return ee.ExitCode()
	default:
		fmt.Fprintln(os.Stderr, "error:", err)
		return 1
	}
}
```

- **`fatalUsage()`** prints usage to stderr and exits `2`.
- **`must(what, err)`** exists so that a failure names its step: `error: chroot /container-fs (run setup-rootfs.sh?): no such file or directory` instead of a bare `no such file or directory`.
- **`exitCode(err)`** converts the command's result into a shell exit status. A normal `exit 3` passes through as `3`. A process killed by a signal reports `-1` from Go's `ExitCode()`, so I translate it to the shell convention **128 + signal number** (SIGKILL, signal 9, becomes `137`).

### 5.7 Every kernel call, mapped

This is the table I wished I had when I started. For each line of Go that touches the kernel: the Go call, the underlying system call, what it does in one sentence, and which isolation layer it implements.

| Go call | Linux syscall / kernel facility | In one sentence | Layer |
|---|---|---|---|
| `Cloneflags: syscall.CLONE_NEWUTS` | `clone(2)` flag `CLONE_NEWUTS` | Start the new process in a new UTS namespace. | 🏷️ Hostname |
| `Cloneflags: syscall.CLONE_NEWPID` | `clone(2)` flag `CLONE_NEWPID` | Start it in a new PID namespace, where it is PID 1. | 🔢 Processes |
| `Cloneflags: syscall.CLONE_NEWNS` | `clone(2)` flag `CLONE_NEWNS` | Start it with its own copy of the mount table. | 🗺️ Mounts |
| `cmd.Run()` with `SysProcAttr` | `clone(2)` + `execve(2)` + `wait4(2)` | Create the process with those flags, run the program, wait for it to exit. | (the launcher) |
| `exec.Command("/proc/self/exe", ...)` | `execve(2)` on the `/proc/self/exe` symlink | Re-run this same binary, as `child`. | (re-exec) |
| `syscall.Sethostname` | `sethostname(2)` | Set the hostname in the **current** UTS namespace. | 🏷️ Hostname |
| `syscall.Mount("none", "/", "", MS_REC\|MS_PRIVATE, "")` | `mount(2)` with `MS_REC \| MS_PRIVATE` | Make every mount under `/` stop sharing events with the host. | 🗺️ Mounts |
| `syscall.Chroot` | `chroot(2)` | Make the rootfs directory this process's `/`. | 🗂️ Filesystem |
| `syscall.Chdir("/")` | `chdir(2)` | Put the working directory inside the new root. | 🗂️ Filesystem |
| `syscall.Mount("proc", "/proc", "proc", 0, "")` | `mount(2)`, filesystem type `proc` | Mount a procfs showing this PID namespace's processes. | 🔢 Processes |
| `syscall.Unmount("/proc", 0)` | `umount(2)` | Detach it again. | 🗺️ Mounts |
| `os.Mkdir(cgroupDir, 0755)` | `mkdir(2)` on cgroupfs | Create the cgroup. | 📊 Resources |
| `os.WriteFile(".../pids.max", "20")` | `write(2)` to a cgroup control file | Cap the cgroup at 20 tasks. | 📊 Resources |
| `os.WriteFile(".../cgroup.procs", pid)` | `write(2)` to `cgroup.procs` | Move the process (and all its threads) into the cgroup. | 📊 Resources |
| `os.Remove(cgroupDir)` | `rmdir(2)` on cgroupfs | Delete the cgroup once it is empty. | 📊 Resources |

> 💡 **A flag that is not in the final code: `Unshareflags`.** My first version also set `Unshareflags: syscall.CLONE_NEWNS`. I looked into why, by reading Go's `syscall/exec_linux.go` (around line 473 in the Go 1.27 source I read). When `Unshareflags` contains `CLONE_NEWNS`, Go itself follows the `unshare(2)` call with the same `mount("none", "/", MS_REC|MS_PRIVATE)` I make explicitly. But `Cloneflags` already creates the mount namespace, and nothing mounts anything before my explicit call in `child()`, so `Unshareflags` was a **second, redundant** mount namespace. I dropped it. The explicit call stays because it is visible, and visible is how I learned what it does.

---
## 6️⃣ Ordering Constraints: Why Every Step Is Where It Is

Almost every line in `child()` has a reason for being *exactly there*. Move it and something breaks, often silently. This is the part I would have gotten wrong without writing it.

```mermaid
flowchart TD
    S1["1. cg()<br/>join the cgroup"] --> S2["2. Sethostname"]
    S2 --> S3["3. make / private<br/>MS_REC + MS_PRIVATE"]
    S3 --> S4["4. Chroot"]
    S4 --> S5["5. Chdir /"]
    S5 --> S6["6. mount proc on /proc"]
    S6 --> S7["7. run the user's command"]
    S7 --> S8["8. Unmount /proc"]
    S8 --> S9["9. child: os.Exit"]
    S9 --> S10["10. run: remove cgroup, os.Exit"]

    W1["After chroot the cgroup<br/>filesystem is invisible"] -.-> S1
    W2["bash reads the hostname<br/>once, when it starts"] -.-> S2
    W3["After chroot, / is not a<br/>mount point: EINVAL"] -.-> S3
    W4["chroot does not move<br/>the working directory"] -.-> S5
    W5["Needs the rootfs /proc<br/>and our PID namespace"] -.-> S6
    W6["os.Exit skips deferred<br/>cleanup"] -.-> S8
    W7["child is a member of the cgroup<br/>and cannot see it"] -.-> S10

    style S1 fill:#fff9c4
    style S3 fill:#bbdefb
    style S4 fill:#bbdefb
    style S7 fill:#c8e6c9
    style S10 fill:#f9a825,color:#000
    style W1 fill:#ffcdd2
    style W2 fill:#ffcdd2
    style W3 fill:#ffcdd2
    style W4 fill:#ffcdd2
    style W5 fill:#ffcdd2
    style W6 fill:#ffcdd2
    style W7 fill:#ffcdd2
```

| # | Rule | Why | What goes wrong otherwise |
|---|---|---|---|
| 1 | **`cg()` before `Chroot`** | The cgroup files live at `/sys/fs/cgroup` on the *host's* filesystem view. After `chroot`, that path points inside the rootfs. | The limit can't be applied. Doing it first also fails fast, before anything else has changed. |
| 2 | **`pids.max` before `cgroup.procs`** | Set the limit, *then* join. | A window where the process is in the cgroup but unlimited. |
| 3 | **`Sethostname` before the command starts** | `bash` reads the hostname **once**, at startup, for `\h` and `$HOSTNAME`. | The prompt would show the old name. In `run()` it would rename the host; after `cmd.Run()` returns it is too late. |
| 4 | **`MS_REC\|MS_PRIVATE` before `Chroot`, and before any mount** | After `chroot`, `/` is just a directory, **not a mount point**, and the propagation call fails with `EINVAL`. Also, on a systemd host `/` is shared, so a mount made first can propagate to the host. | Either the call fails, or `/proc` leaks into the host's mount table. |
| 5 | **`Chdir("/")` immediately after `Chroot`** | `chroot` moves the root but not the working directory. | The process could still stand in a directory outside the new root. |
| 6 | **Mount `/proc` after `Chroot`, from inside the PID namespace** | The target must be the *rootfs's* `/proc` directory. And a procfs shows the PID namespace of whoever mounts it. | Mounting it earlier (or from `run`) would show the host's processes. |
| 7 | **Run, keep `err`, `Unmount`, *then* `os.Exit`** | `os.Exit` skips deferred functions, so a `defer` for cleanup would never run. | Cleanup silently skipped. |
| 8 | **Remove the cgroup in `run()`, not `child()`** | A cgroup can only be removed when **empty**, and `child` is a member of it. It also cannot see `/sys/fs/cgroup` after `chroot`. | `rmdir` fails with `EBUSY`. Only the host-side launcher can do it. |

> 💡 **Key insight:** Rule 4 is the one that surprised me most. I thought `CLONE_NEWNS` made mounts private automatically. It makes a *copy* of the mount table, but copies of shared mounts stay shared. "Isolated mount namespace" and "private mount namespace" are not the same thing until you say `MS_PRIVATE`.

---

## 7️⃣ Tracing One Container Run

From the moment I press Enter to the moment the host prompt comes back, every step is either a system call or a Go operation:

```mermaid
sequenceDiagram
    autonumber
    actor You
    participant Run as run (host namespaces)
    participant K as Linux kernel
    participant Child as child (PID 1)
    participant Bash as /bin/bash

    You->>Run: sudo ./containers-from-scratch run /bin/bash
    Run->>Run: print Running, remove any stale cgroup
    Run->>K: clone(2) with NEWUTS + NEWPID + NEWNS
    K-->>Child: new process, PID 1 in three new namespaces
    Child->>Child: execve /proc/self/exe, main() sees "child"
    Child->>K: mkdir cgroup, write pids.max, write cgroup.procs
    Child->>K: sethostname("container")
    Child->>K: mount / as MS_REC + MS_PRIVATE
    Child->>K: chroot("/container-fs"), chdir("/")
    Child->>K: mount("proc", "/proc", "proc")
    Child->>Bash: fork + exec /bin/bash with HOSTNAME=container
    Bash-->>You: interactive shell, hostname is container
    You->>Bash: exit
    Bash-->>Child: process ends, wait4 returns
    Child->>K: umount("/proc")
    Child-->>Run: PID 1 exits, kernel destroys the namespaces
    Run->>K: rmdir the cgroup
    Run-->>You: exit with the command's status, host prompt returns
```

| Step | Who | What happens | Syscall / Go operation |
|---|---|---|---|
| 1 | me | Type the command. `sudo` makes it run as root. | `execve(2)` as UID 0 |
| 2 | `run` | Print `Running [...]`, remove a stale cgroup if one exists. | `fmt.Printf`, `rmdir(2)` |
| 3 | `run` → kernel | Create `child` in three new namespaces. | `clone(2)` with `CLONE_NEWUTS\|CLONE_NEWPID\|CLONE_NEWNS` |
| 4 | `child` | Starts as PID 1 and re-runs this binary. | `execve(2)` on `/proc/self/exe` |
| 5 | `child` | `main()` sees `child`, calls `child()`, prints the second `Running` line. | Go |
| 6 | `child` | Create the cgroup, set the limit, join it. | `mkdir(2)`, two `write(2)` calls |
| 7 | `child` | Set the container's hostname. | `sethostname(2)` |
| 8 | `child` | Stop mount events from reaching the host. | `mount(2)` with `MS_REC\|MS_PRIVATE` |
| 9 | `child` | Enter the rootfs. | `chroot(2)`, `chdir(2)` |
| 10 | `child` | Mount the container's own `/proc`. | `mount(2)`, type `proc` |
| 11 | `child` | Start the user's command with `HOSTNAME=container`. | `clone(2)`/`fork` + `execve(2)`; bash gets a small PID (7 in my run) |
| 12 | me | Work inside the container. | — |
| 13 | `bash` | `exit`. `child`'s `wait4(2)` returns. | `exit(2)`, `wait4(2)` |
| 14 | `child` | Unmount `/proc` and exit with bash's status. | `umount(2)`, `exit(2)` |
| 15 | kernel | PID 1 exited, so any leftover process in the namespace is killed and the namespaces are destroyed. | (kernel) |
| 16 | `run` | `wait4(2)` returns. Remove the cgroup, exit with the same status. | `rmdir(2)`, `exit(2)` |
| 17 | me | Back at the host prompt. `hostname` is still `fedora`. | — |

---

## 8️⃣ The Five Isolation Layers, Mapped to Code

| Layer | Mechanism | Kernel flag / syscall | What it isolates | Where in the code | How I verify it |
|---|---|---|---|---|---|
| **🏷️ Hostname** | UTS namespace | `CLONE_NEWUTS` + `sethostname(2)` | The hostname | `run()` `Cloneflags`; `child()` `Sethostname` | Inside: `hostname` prints `container`. On the host, after `exit`: `hostname` still prints `fedora`. |
| **🔢 Process tree** | PID namespace | `CLONE_NEWPID` | Process IDs and the process list | `run()` `Cloneflags` | Inside: `ps aux` lists only three processes. On the host: `grep NSpid /proc/<child pid>/status` shows `<host pid> 1`. |
| **🗂️ Filesystem view** | `chroot` | `chroot(2)` + `chdir(2)` | Which files can be named | `child()` `Chroot`, `Chdir` | Inside: `ls /` shows the rootfs; `cat /home/manishbishwakarma/host-secret.txt` gives `No such file or directory`. |
| **🗺️ Mounts and `/proc`** | Mount namespace + private propagation + procfs | `CLONE_NEWNS`, `mount(2)` with `MS_REC\|MS_PRIVATE`, `mount(2)` type `proc` | The mount table; `/proc` | `run()` `Cloneflags`; `child()` `Mount` (twice) | On the host: `mount \| grep container-fs` prints nothing, even while the container runs. |
| **📊 Resource usage** | cgroup v2, `pids` controller | `mkdir`, `pids.max`, `cgroup.procs` | The number of tasks | `cg()` | Inside: `cat /proc/self/cgroup` prints `0::/demo-container`. On the host: `cat /sys/fs/cgroup/demo-container/pids.max` prints `20`. Then run the fork bomb. |

I refer to function names instead of line numbers on purpose: line numbers shift every time the file changes, but `child()` stays `child()`.

---

## 9️⃣ The "Aha" Transcript

This is one real session, unedited, apart from the working-directory name in the host prompt:

```console
manishbishwakarma@fedora:~/Development/Projects/container-from-scratch$ sudo ./containers-from-scratch run /bin/bash
[sudo] password for manishbishwakarma:
Running [/bin/bash]
Running [/bin/bash]
bash: warning: setlocale: LC_ALL: cannot change locale (en_US.utf8): No such file or directory
bash-5.3# # Inside the container
bash-5.3# hostname
container
bash-5.3# echo $$
7
bash-5.3# ps aux
USER         PID %CPU %MEM    VSZ   RSS TTY      STAT START   TIME COMMAND
root           1  0.0  0.0 1227692 2676 ?        Sl   04:52   0:00 /proc/self/exe child /bin/bash
root           7  0.0  0.0   4608  4128 ?        S    04:52   0:00 /bin/bash
root           9  0.0  0.0   5840  3756 ?        R+   04:53   0:00 ps aux
bash-5.3# ls /proc/1/task
1  2  3  4  5
bash-5.3# cat /proc/self/cgroup
0::/demo-container
bash-5.3# ls /
afs  bin  boot	dev  etc  home	lib  lib64  media  mnt	opt  proc  root  run  sbin  srv  sys  tmp  usr	var
bash-5.3# cat /etc/passwd | head -3
root:x:0:0:Super User:/root:/bin/bash
bin:x:1:1:bin:/bin:/usr/sbin/nologin
daemon:x:2:2:daemon:/sbin:/usr/sbin/nologin
bash-5.3# cat /home/manishbishwakarma/host-secret.txt
cat: /home/manishbishwakarma/host-secret.txt: No such file or directory
bash-5.3# :(){ :|:& };:
[1] 17
bash-5.3# bash: fork: retry: Resource temporarily unavailable
(repeated ~40 times)
bash: fork: Resource temporarily unavailable
exit
exit
manishbishwakarma@fedora:~/Development/Projects/container-from-scratch$ hostname
fedora
manishbishwakarma@fedora:~/Development/Projects/container-from-scratch$ mount | grep container-fs
manishbishwakarma@fedora:~/Development/Projects/container-from-scratch$
```

### 🔎 Reading it line by line

| What I typed or saw | What it proves |
|---|---|
| `Running [/bin/bash]` twice | Two processes ran the same `fmt.Printf`: `run`, then `child`. The re-exec is real. |
| `setlocale: LC_ALL ... cannot change locale` | Harmless. The host's `LC_ALL=en_US.utf8` was inherited, but my minimal rootfs doesn't ship that locale's data. |
| `hostname` → `container` | The UTS namespace and `Sethostname` worked. |
| `echo $$` → `7` | The shell is **not** PID 1 and **not** PID 2. See below. |
| `ps aux`: three lines | The PID namespace and the private `/proc` work. The host has hundreds of processes; none are visible. |
| PID 1 is `/proc/self/exe child /bin/bash` | PID 1 is the re-exec'd Go binary, and its command line is the re-exec itself. |
| `ls /proc/1/task` → `1 2 3 4 5` | PID 1 had five **live threads** at that moment. |
| `cat /proc/self/cgroup` → `0::/demo-container` | The process is inside the cgroup v2 I created. |
| `ls /` | The rootfs: no `container-fs`, and the `home` here is the rootfs's own empty one. |
| `cat /etc/passwd` | The rootfs's file (`Super User`, `nologin` entries), not the host's. |
| `cat /home/manishbishwakarma/host-secret.txt` → *No such file* | The file exists on the host. It is unreachable from inside. |
| `:(){ :|:& };:` → `fork: retry` | The fork bomb hit the cgroup limit (below). |
| `hostname` → `fedora` | After exit, the host's hostname is untouched. |
| `mount \| grep container-fs` → *nothing* | No mount leaked to the host. |

### 🎯 The Aha Number: Why `echo $$` Is 7

I expected the shell to be **PID 2**: the Go program is PID 1, so surely its first child is 2. That is the common misconception, and it is wrong. In my previous chapter `unshare --fork` made bash PID 1 and `echo $$` printed `1`; here PID 1 is my Go binary and bash is a *child* of it. But why 7?

The reason: **threads use the same number sequence as processes.** Linux hands out the next free number whether the new thing is a process or a thread. And a Go program is not single-threaded. Its runtime creates **threads** for garbage collection, scheduling and system calls, and creates and retires them continuously.

```mermaid
flowchart LR
    P1["PID 1<br/>child<br/>the Go binary"] --> T["PIDs 2 to 6<br/>consumed by Go<br/>runtime threads"]
    T --> P7["PID 7<br/>/bin/bash"]
    P7 --> P8["PID 8<br/>almost certainly the<br/>external hostname command"]
    P8 --> P9["PID 9<br/>ps aux"]

    LIVE["ls /proc/1/task<br/>→ 1 2 3 4 5<br/>five live threads"] -.-> T

    style P1 fill:#4ecdc4,color:#fff
    style T fill:#fff9c4
    style P7 fill:#c8e6c9
    style P9 fill:#bbdefb
    style LIVE fill:#f9a825,color:#000
```

| PID | Who | Evidence |
|---|---|---|
| **1** | `child`, the re-exec'd Go binary | `ps aux` shows `/proc/self/exe child /bin/bash` |
| **2 to 6** | Threads created by Go's runtime | `ls /proc/1/task` printed `1 2 3 4 5`. Go's runtime creates and destroys threads continuously, so these numbers were consumed by threads that may or may not still be alive. |
| **7** | `/bin/bash` | `echo $$` and `ps aux` both say 7 |
| **8** | Almost certainly the external `hostname` command | It ran between `echo $$` and `ps aux`; the numbers 7 and 9 bracket it |
| **9** | `ps aux` | `ps aux` lists itself |

The exact number varies from run to run and from machine to machine, because it depends on how many threads Go's runtime has started. The **stable** facts are the ones that matter: PID 1 is the re-exec'd binary, and everything else is a small, growing number.

> 💡 **Key insight:** PIDs are just a counter. A thread, a process and a thread that already exited all burn a number. That is why checking `echo $$ == 2` is the wrong test, and why I verify PID 1 with `NSpid` from the host instead.

> 🧭 **The DevOps insight:** This is also why the cgroup limit is `pids.max = 20` and not `5`. `pids.max` counts **tasks, including threads**. At the prompt, `pids.current` was **6** (the Go runtime's threads plus bash), leaving about 14 free slots. On a machine where Go runs more threads, 20 could be too tight.

### 💣 The Fork Bomb "Aha"

`:(){ :|:& };:` defines a shell function named `:`. Its body runs `:` piped into `:`, in the background. Then it calls it. Every call starts two more calls, so the number of processes **doubles** each round. On an unprotected machine, that is a freeze.

```mermaid
flowchart LR
    B["💣 :(){ :|:& };:<br/>wants hundreds of processes"] --> F["fork(2) requests"]
    F --> CG["demo-container cgroup<br/>pids.max = 20"]
    CG -->|"tasks 1 to 20"| OK["✅ created"]
    CG -->|"task 21 and beyond"| NO["❌ EAGAIN<br/>fork: Resource temporarily unavailable"]
    NO --> R["bash retries ~40 times,<br/>then gives up"]
    HOST["🖥️ The host's processes<br/>different cgroup"] -.->|"never touched"| CG

    style B fill:#ff6b6b,color:#fff
    style CG fill:#fff9c4
    style OK fill:#c8e6c9
    style NO fill:#ffcdd2
    style HOST fill:#bbdefb
```

What I measured from a second terminal:

| Moment | Reading |
|---|---|
| Before the bomb | `pids.current` = **6** |
| During the bomb | `pids.current` = **20** (pinned at `pids.max`) for about 3 seconds |
| Host load average, during the bomb | **0.78, 1.12, 1.13**: the host stayed completely responsive |
| After the retries failed | `cgroup.procs` had dropped to **2** entries; the bomb's children had died |
| After `exit` | The cgroup directory was gone; no `containers-from-scratch` process remained |

Notice how I got out: I typed **`exit`**. It is a shell **builtin**, so bash doesn't need to `fork` to run it, which is exactly what the cgroup now forbids. When bash exited, `child` (PID 1) unmounted `/proc` and exited, and the kernel killed everything left in the namespace, including the bomb. And the container's own exit status came back out to the host.

> 🧭 **The DevOps insight:** If the shell is too clogged to type into, there is a way out from the host: `echo 1 | sudo tee /sys/fs/cgroup/demo-container/cgroup.kill` kills every process in that cgroup (kernel 5.14 and later).

My verification script runs this whole scenario automatically. `sudo ./verify.sh --with-bomb` printed **39 passed, 0 failed**, including "the shell could still exit with its own status (7)".

---
## 1️⃣0️⃣ What I Learned the Hard Way

Every one of these cost me time. Each has a symptom, a cause, and a check that tells the truth.

### 🪤 1. The stale binary that renamed my host

While adding the UTS namespace, I ran a binary I hadn't rebuilt yet. It had no `CLONE_NEWUTS`. Inside the "container" I typed `hostname container`, and my prompt kept saying `@fedora`, so everything looked fine. After `exit`, `hostname` **on the host** printed `container`. I had renamed my real machine. I fixed it with `sudo hostnamectl set-hostname fedora`.

> 💡 **Key insight:** If `hostname something` inside the container changes the **host's** hostname, the binary is stale or has no UTS namespace. Always run `hostname` on the host after exiting, as a safety net.

The habit I built from it:

```bash
go build -o containers-from-scratch . && sudo ./containers-from-scratch run /bin/bash   # build and run in ONE line
[ main.go -nt containers-from-scratch ] && echo "STALE BINARY: rebuild"                # is the binary older than the source?
```

(A `grep` on the source proves the *source* has the new code. It says nothing about the *binary*.)

### 🪤 2. The prompt and `$HOSTNAME` are not ground truth

My prompt kept showing the old name because **bash reads the hostname once, when it starts**. That is also why `Sethostname` must run *before* the command starts (section 6). And `$HOSTNAME` is worse: bash only sets it if it isn't already in the environment, and `sudo` passes the host's value along, so my container printed `fedora` for `echo $HOSTNAME` while `hostname` printed `container`.

| Source | Trustworthy? | Why |
|---|---|---|
| `hostname`, `uname -n`, `cat /proc/sys/kernel/hostname` | ✅ Ground truth | They ask the kernel *now*. |
| The prompt (`\h`) | ❌ | Read once when bash started. |
| `$HOSTNAME` | ❌ | Inherited from the environment if already set. |

### 🪤 3. PID numbers are not what I assumed

I assumed bash would be PID 2. It was 7, because Go's runtime threads use up numbers 2 to 6. The full explanation is in section 9. The lesson: **check PID 1 with `NSpid` from the host, not with `echo $$` from the inside.**

### 🪤 4. Ctrl+C is not what it seems

Where Ctrl+C goes depends on **process groups**. A terminal has one *foreground process group*, and Ctrl+C sends SIGINT to every process in it.

| Situation | What Ctrl+C does |
|---|---|
| At the bash prompt inside the container | **Nothing to the container.** Interactive bash puts itself in its own process group and makes that the terminal's foreground group. `run` and `child` are in a different group and never receive it. |
| During a fork bomb | **Doesn't stop it.** The bomb's processes are background jobs (`&`), outside the foreground group. Type `exit`. |
| `run sleep 100` (no interactive shell) | **Kills everything.** `run`, `child` and `sleep` share one foreground group, so all three die. `run` never reaches its cleanup. |

You can see it from a second terminal while the container runs:

```bash
ps -eo pid,pgid,tpgid,args | grep -E 'containers-from-scratch|/proc/self/exe child|/bin/bash'
```

For the interactive shell, the `pgid` of `/bin/bash` equals `tpgid` (the terminal's foreground group), while `run` and `child` share a different `pgid`.

### 🪤 5. Testing from the host needs two terminals

My first host-side checks failed in a confusing way. I ran the container in the foreground, so by the time I got to type `pgrep` the container had already exited. On the second try my `sudo` credentials had expired, and `pgrep` found a leftover **zombie** process. Reading its `/proc/<pid>/root` returned nothing and its `mountinfo` didn't exist.

The routine that works:

1. **Terminal 1:** `sudo -v`, then run the container, and leave it running.
2. **Terminal 2:** run the checks while it is alive. Don't Ctrl+C the container before the checks finish.
3. Check the PID you found isn't a zombie: `ps -o pid,stat,args -p <pid>`. A state of `Z` means it already exited.

### 🪤 6. Which commands need `sudo`

`pgrep` works without `sudo`: `/proc/<pid>/cmdline` is world-readable. But reading a root-owned process's `/proc/<pid>/root` or `/proc/<pid>/mountinfo` **does** need `sudo`. I had assumed all `/proc` reads were the same.

### 🪤 7. `pids.max` counts threads

Setting `pids.max` to 20 sounded generous. But the Go runtime's own threads plus bash already use about 6, and `pids.current` at the prompt read 6. A bigger limit would be safer on a machine where Go starts more threads.

### 🪤 8. `CLONE_NEWNS` is not "private"

I assumed a new mount namespace meant private mounts. It means a **copy**, and copies of shared mounts stay shared. Without `MS_REC|MS_PRIVATE`, a `/proc` mounted inside could appear on the host. I confirmed Go's own `Unshareflags` handling by reading the standard library source (section 5.7), then kept the explicit call because it is the one I can see.

### 🪤 9. Not everything dies with the container

When the container exits, the kernel destroys its namespaces and unmounts its mounts automatically. But the **cgroup directory** is ordinary host state. If `run` is killed (Ctrl+C on a non-interactive command, or `kill -9`) before its cleanup, an empty `/sys/fs/cgroup/demo-container` is left behind. I made the next `run` remove a stale one at startup, and I can always remove it by hand with `sudo rmdir /sys/fs/cgroup/demo-container`.

> 🧭 **The DevOps insight:** "What outlives the process?" is a question worth asking about every resource. Namespaces and mounts vanish with the last process. Cgroup directories, files, and network devices do not. A container runtime's real job includes cleaning up what the kernel won't.

---

## 1️⃣1️⃣ What's Not in Scope (And Where It Would Go)

My container is deliberately small. These are the real-world features it does **not** have, what each would add, and where it would slot in:

| Feature | What it would add | Where it would go in this code |
|---|---|---|
| **Networking** | A network namespace (`CLONE_NEWNET`) plus a **veth pair**, so the container has its own interfaces and IP. I did this by hand in the previous chapter. | A new flag in `Cloneflags`. The host side must create the veth and move one end into the child's namespace *after* the child exists, and the child must wait for that before starting the command, so the two processes need a way to synchronize. |
| **User namespaces** | `CLONE_NEWUSER` with UID/GID mappings, so root *inside* the container is an unprivileged user on the host. The biggest security upgrade. | `Cloneflags` plus `SysProcAttr`'s UID and GID mapping fields. |
| **`pivot_root`** | Replaces `chroot`. Swaps the root mount and unmounts the old one, so there is no path back out. | Replaces `Chroot` and `Chdir("/")` in `child()`. The rootfs must first be a mount point of its own. |
| **Image layers (overlayfs)** | Stacks read-only image layers with a writable layer on top, instead of one plain directory. | A `mount -t overlay` step in `child()` before entering the new root. |
| **seccomp** | A filter that blocks syscalls the container should never make, shrinking the attack surface. | The very last step in `child()`, right before the command starts, so it doesn't block my own setup calls. |
| **Capabilities** | Dropping most of root's powers (for example `CAP_SYS_ADMIN`) so root inside is weak. | Also right before the command starts. |
| **More cgroup controllers** | CPU and memory limits (`cpu.max`, `memory.max`). Same mechanism as `pids.max`: write a number to a file. | More `os.WriteFile` calls in `cg()`. |
| **IPC, cgroup and time namespaces** | Isolating System V IPC, the cgroup view, and the clock. | One more flag each in `Cloneflags`. |

> 🧭 **The DevOps insight:** Look at the "where it would go" column: nothing needs a different *architecture*. Every item is one more flag or one more step in the same two-process structure. That is what I mean when I say the re-exec pattern is the foundation.

---

## 📎 Appendix: The Complete Program

The whole thing, in one piece. Every excerpt above came from this file.

<details>
<summary>📄 <b>main.go</b> (click to expand)</summary>

```go
// containers-from-scratch: a container runtime built from Linux primitives.
// Isolates a process via namespaces (UTS/PID/mount), chroot, and cgroup v2.
// Usage: sudo ./containers-from-scratch run /bin/bash
package main

import (
	"errors"
	"fmt"
	"os"
	"os/exec"
	"path/filepath"
	"strconv"
	"syscall"
)

// rootfs is the directory the container will use as its "/".
// Create it once with: sudo ./setup-rootfs.sh
const rootfs = "/container-fs"

const containerHostname = "container"

// cgroupDir is the container's cgroup (v2 only). child() creates it and
// joins it; run() removes it after the container exits.
const (
	cgroupRoot = "/sys/fs/cgroup"
	cgroupDir  = cgroupRoot + "/demo-container"
)

const usage = `Usage:
  containers-from-scratch run <cmd> [args...]

Example:
  sudo ./containers-from-scratch run /bin/bash
`

func main() {
	if len(os.Args) < 2 {
		fatalUsage()
	}
	switch os.Args[1] {
	case "run":
		if len(os.Args) < 3 {
			fatalUsage()
		}
		run()
	case "child": // internal: started by "run", not meant to be typed
		if len(os.Args) < 3 {
			fatalUsage()
		}
		child()
	case "-h", "--help", "help":
		fmt.Print(usage)
	default:
		fatalUsage()
	}
}

// run re-executes this binary as "child" inside new UTS, PID and mount namespaces.
func run() {
	fmt.Printf("Running %v\n", os.Args[2:])

	// A previous run that was killed (Ctrl+C, kill -9) may have left its
	// cgroup behind. Removing it fails harmlessly if it is still in use.
	_ = os.Remove(cgroupDir)

	cmd := exec.Command("/proc/self/exe", append([]string{"child"}, os.Args[2:]...)...)
	cmd.Stdin = os.Stdin
	cmd.Stdout = os.Stdout
	cmd.Stderr = os.Stderr

	// CLONE_NEWUTS: new hostname namespace.
	// CLONE_NEWPID: new PID namespace; the child becomes PID 1 inside it.
	// CLONE_NEWNS:  new mount namespace, so our mounts are not the host's.
	// All need root (CAP_SYS_ADMIN).
	cmd.SysProcAttr = &syscall.SysProcAttr{
		Cloneflags: syscall.CLONE_NEWUTS | syscall.CLONE_NEWPID | syscall.CLONE_NEWNS,
	}

	err := cmd.Run()

	// The cgroup lives on the host and can only be removed once it is empty.
	// The child is a member of it, and after chroot cannot even see it, so
	// only this process, outside the container, can clean it up.
	if rerr := os.Remove(cgroupDir); rerr != nil && !os.IsNotExist(rerr) {
		fmt.Fprintln(os.Stderr, "warning: remove cgroup:", rerr)
	}
	os.Exit(exitCode(err))
}

// child runs inside the new namespaces: configure the container, then
// start the user's command.
func child() {
	fmt.Printf("Running %v\n", os.Args[2:])

	// First, and before chroot: after chroot /sys/fs/cgroup is not visible.
	// Doing it first also fails fast, before anything else is changed.
	cg()

	// Must happen BEFORE the command starts: bash reads the hostname once at
	// startup. Safe here: we are in our own UTS namespace, so the host's
	// hostname is untouched.
	must("set hostname", syscall.Sethostname([]byte(containerHostname)))

	// Make every mount private BEFORE chroot and before we mount anything.
	// systemd hosts mark "/" as shared, so otherwise the /proc mount below
	// would propagate back into the host. After chroot "/" is no longer a
	// mount point, and this call would fail with EINVAL.
	must("make / private", syscall.Mount("none", "/", "", syscall.MS_REC|syscall.MS_PRIVATE, ""))

	// The container's root directory is now our rootfs. chroot does not move
	// the working directory, so chdir("/") is required, or we could still be
	// standing in a directory outside the new root.
	must("chroot "+rootfs+" (run setup-rootfs.sh?)", syscall.Chroot(rootfs))
	must("chdir /", syscall.Chdir("/"))

	// A fresh procfs, mounted from inside our PID namespace: ps now lists
	// only the container's processes.
	must("mount /proc (does "+rootfs+"/proc exist?)", syscall.Mount("proc", "/proc", "proc", 0, ""))

	cmd := exec.Command(os.Args[2], os.Args[3:]...)
	cmd.Stdin = os.Stdin
	cmd.Stdout = os.Stdout
	cmd.Stderr = os.Stderr
	// bash only sets $HOSTNAME when it is not already inherited, and sudo
	// passes the host's value along, so set it explicitly.
	cmd.Env = append(os.Environ(), "HOSTNAME="+containerHostname, "LC_ALL=C")

	// Keep the command's result instead of exiting: os.Exit skips defers and
	// would skip the cleanup below. We exit only after unmounting.
	err := cmd.Run()

	// Tidy-up. The mount namespace dies with us anyway; a failure here must
	// not hide the command's own exit status, so only warn.
	if uerr := syscall.Unmount("/proc", 0); uerr != nil {
		fmt.Fprintln(os.Stderr, "warning: unmount /proc:", uerr)
	}
	os.Exit(exitCode(err))
}

// cg puts this process, and everything it starts later, into a cgroup that
// allows at most 20 tasks. Processes AND threads count, and the Go runtime
// already uses several threads, so the shell inside gets less than 20.
func cg() {
	// cgroup v2 has cgroup.controllers in its root. On a v1 host the mkdir
	// below would "work" on a plain tmpfs and silently limit nothing.
	_, err := os.Stat(filepath.Join(cgroupRoot, "cgroup.controllers"))
	must("cgroup v2 not found at "+cgroupRoot, err)

	if err := os.Mkdir(cgroupDir, 0755); err != nil && !os.IsExist(err) {
		must("create cgroup", err)
	}
	// Set the limit first, then join, so there is never a moment without it.
	// "permission denied" here as root means the pids controller is not
	// enabled in the parent's cgroup.subtree_control.
	must("set pids.max (is pids enabled in "+cgroupRoot+"/cgroup.subtree_control?)",
		os.WriteFile(filepath.Join(cgroupDir, "pids.max"), []byte("20"), 0700))
	// os.Getpid() is 1 here (our PID inside the new PID namespace). The
	// kernel reads PIDs written to cgroup.procs in the writer's namespace,
	// so "1" means "me". All our threads move together.
	must("join cgroup", os.WriteFile(filepath.Join(cgroupDir, "cgroup.procs"), []byte(strconv.Itoa(os.Getpid())), 0700))
}

func fatalUsage() {
	fmt.Fprint(os.Stderr, usage)
	os.Exit(2)
}

// must stops with a message naming the failed step (no stack trace).
func must(what string, err error) {
	if err != nil {
		fmt.Fprintf(os.Stderr, "error: %s: %v\n", what, err)
		os.Exit(1)
	}
}

// exitCode turns the command's result into our own exit status, so that
// `exit 3` inside the container gives 3 outside, with no Go stack trace.
func exitCode(err error) int {
	var ee *exec.ExitError
	switch {
	case err == nil:
		return 0
	case errors.As(err, &ee):
		// Killed by a signal: ExitCode() is -1. Shells report 128+signal.
		if ws, ok := ee.Sys().(syscall.WaitStatus); ok && ws.Signaled() {
			return 128 + int(ws.Signal())
		}
		return ee.ExitCode()
	default:
		fmt.Fprintln(os.Stderr, "error:", err)
		return 1
	}
}
```

</details>

---

## 🧾 Summary

| Concept | One-line takeaway |
|---|---|
| **Container** | A normal Linux process with isolation applied by the kernel. It is not a virtual machine. |
| **Container vs VM** | A VM virtualizes hardware and runs its own kernel; a container shares the host kernel and only filters what a process sees. |
| **The three primitives** | `chroot` limits which files it sees, namespaces limit which resources it sees, cgroups limit how much it uses. |
| **From `unshare` to code** | By hand the shell is PID 1; in Go my own binary is PID 1 and the shell is its child. |
| **chroot** | `chroot(2)` changes the process's root directory; it is isolation of the *view*, not a security boundary. |
| **`chdir("/")`** | `chroot` doesn't move the working directory, so it must be paired with an immediate `chdir("/")`. |
| **Rootfs** | The container's "image" is just a directory holding a minimal root filesystem, built once with `dnf5 --installroot`. |
| **UTS namespace** | `CLONE_NEWUTS` gives the process a private hostname; `sethostname(2)` changes it only inside. |
| **PID namespace** | `CLONE_NEWPID` makes the first process PID 1; every process has one PID per namespace level. |
| **`NSpid`** | The `NSpid` line in `/proc/<pid>/status` shows a process's host PID and its container PID side by side. |
| **PID 1 exits** | When PID 1 of a namespace exits, the kernel kills every other process in it. |
| **Mount namespace** | `CLONE_NEWNS` gives the process a *copy* of the mount table, not automatically a private one. |
| **Mount propagation** | On a systemd host `/` is shared, so mounts can leak to the host unless propagation is made private. |
| **`MS_REC\|MS_PRIVATE`** | `MS_PRIVATE` stops a mount sharing events with peers and `MS_REC` applies it to every mount below `/`. |
| **Private `/proc`** | A procfs shows the PID namespace of whoever mounted it, so mounting one inside makes `ps` list only container processes. |
| **cgroup v2** | One hierarchy at `/sys/fs/cgroup`; `mkdir` creates a cgroup, and controller files are plain files you write numbers into. |
| **`pids.max`** | Caps the number of tasks (processes **and** threads) in a cgroup; the limit is enforced at `fork()`. |
| **`cgroup.procs`** | Writing a PID there moves that process, with all its threads, into the cgroup. |
| **`cgroup.subtree_control`** | A controller's files appear in a child cgroup only if the parent enables that controller here. |
| **Namespaces vs cgroups** | Namespaces decide what a process *sees*; cgroups decide how much it can *use*. |
| **The tricky part** | A namespace can only be configured from the inside, but the kernel creates one only when a process starts. |
| **The re-exec pattern** | The program starts itself (`/proc/self/exe`) as `child`, so setup code runs inside the new namespaces. |
| **`run` vs `child`** | Same binary, two roles: `run` is the launcher on the host; `child` is the container's init, PID 1. |
| **`/proc/self/exe`** | A symlink that always points at the running binary, so a program can re-run itself without knowing its path. |
| **Two `Running` lines** | The cheapest proof that two processes ran the same code. |
| **`Cloneflags`** | The flags Go passes to `clone(2)`, creating the new namespaces for the new process. |
| **Root requirement** | Creating these namespaces needs `CAP_SYS_ADMIN`, so the program runs under `sudo`. |
| **`cg()` before `Chroot`** | After `chroot` the cgroup filesystem is invisible, so the cgroup must be joined first. |
| **Limit, then join** | Set `pids.max` before writing `cgroup.procs`, so there is no unlimited moment. |
| **`Sethostname` before exec** | Bash reads the hostname once at startup, and doing it in `run()` would rename the host. |
| **Private before `Chroot`** | After `chroot` `/` is not a mount point, so the propagation change would fail with `EINVAL`. |
| **`os.Exit` and cleanup** | `os.Exit` skips deferred functions, so `child` keeps the result, unmounts, and only then exits. |
| **Cgroup removed by `run`** | A cgroup can only be removed when empty, and `child` is a member and cannot see it after `chroot`. |
| **`os.Getpid()` is 1** | The kernel reads a PID written to `cgroup.procs` in the writer's PID namespace, so `1` means "me". |
| **`Unshareflags`** | Go already makes `/` private for it, but `Cloneflags` already creates the namespace, so it is redundant here. |
| **Exit codes** | `exit 3` inside gives `3` outside, and death by a signal gives `128 + signal` (137 for SIGKILL). |
| **`must(what, err)`** | A failure should name its step, not just say `no such file or directory`. |
| **The `echo $$` number** | The shell is PID 7, not 1 or 2, because Go's runtime threads use up the numbers in between. |
| **PIDs are a counter** | A thread, a process, and a thread that already exited all burn a number. |
| **Fork bomb containment** | The cgroup refuses the 21st task with `EAGAIN`, so the bomb pins at 20 and the host is untouched. |
| **Getting out of a bomb** | `exit` is a shell builtin and needs no fork, so it still works. Ctrl+C doesn't stop background jobs. |
| **Stale binary** | If `hostname x` inside changes the host's name, rebuild; always check `hostname` on the host after exit. |
| **Ground truth for the hostname** | `hostname`, `uname -n` and `/proc/sys/kernel/hostname`, not the prompt or `$HOSTNAME`. |
| **Ctrl+C** | At the bash prompt it never reaches `run` or `child`, but on a non-interactive command it kills them all. |
| **Host-side testing** | Use two terminals, run `sudo -v` first, and check the PID isn't a zombie. |
| **What needs `sudo`** | Reading a root process's `/proc/<pid>/root` and `mountinfo`; plain `pgrep` doesn't. |
| **What outlives the container** | Cgroup directories and files do; namespaces and mounts vanish with the last process. |
| **Self-heal** | `run` removes a stale cgroup at startup, so a killed run never blocks the next one. |
| **Out of scope** | Networking, user namespaces, `pivot_root`, overlayfs, seccomp and capabilities each slot into the same two-process design. |

---
