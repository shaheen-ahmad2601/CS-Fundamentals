<div align="center">

# 🖥️ Operating Systems Playbook

**Part of [CS Fundamentals](../) · How your computer actually runs code: from the CPU core up to your Python process.**

*Visual · Concise · Engineer-focused*

</div>

---

## 📑 Contents

1. [The Big Picture](#1-the-big-picture)
2. [OS Components](#2-os-components)
3. [CPU: Cores, Threads & Caches](#3-cpu-cores-threads--caches)
4. [The Memory Hierarchy](#4-the-memory-hierarchy)
5. [Processes & Threads](#5-processes--threads)
6. [CPU Scheduling](#6-cpu-scheduling)
7. [Virtual Memory & Paging](#7-virtual-memory--paging)
8. [Concurrency: Races, Locks & Deadlocks](#8-concurrency-races-locks--deadlocks)
9. [I/O, Interrupts & File Systems](#9-io-interrupts--file-systems)
10. [End-to-End: What Happens When You Run a Program](#10-end-to-end-what-happens-when-you-run-a-program)
11. [🧠 Knowledge: How Much RAM Do You Need?](#11--knowledge-how-much-ram-do-you-need)
12. [Cheat Sheet](#12-cheat-sheet)

---

## 1. The Big Picture

An **Operating System** is the software layer that **manages hardware** and **gives programs a safe, simple way to use it**. It has three jobs:

| Job | What it means | Example |
|---|---|---|
| **Abstraction** | Hides messy hardware behind clean APIs | `open("file.txt")` instead of telling the SSD controller which blocks to read |
| **Resource management** | Shares the CPU, RAM and disk among many programs | 300 processes running on 8 cores |
| **Isolation & protection** | Stops programs from breaking each other or the system | Chrome crashing doesn't take down VS Code |

<p align="center"><img src="assets/os-architecture.svg" alt="OS Architecture" width="850"/></p>

> **Key idea: user mode vs kernel mode.** The CPU itself enforces two privilege levels. Your code runs in **user mode** (Ring 3) and **cannot** touch hardware directly. To do anything privileged (read a file, open a socket, allocate memory), it makes a **system call**. The CPU then switches to **kernel mode** (Ring 0), the kernel does the work, and control returns to your code.

```mermaid
sequenceDiagram
    participant App as Your App (user mode)
    participant Lib as libc / runtime
    participant K as Kernel (kernel mode)
    participant HW as Disk
    App->>Lib: file.read()
    Lib->>K: syscall read(fd, buf, n)
    Note over K: CPU switches Ring 3 → Ring 0
    K->>HW: request blocks (via driver)
    HW-->>K: data (interrupt when done)
    K-->>Lib: copy bytes into buf
    Note over K: CPU switches Ring 0 → Ring 3
    Lib-->>App: returns data
```

---

## 2. OS Components

| Component | Responsibility | Analogy |
|---|---|---|
| **Kernel** | Core of the OS; always in memory, runs privileged | Building management |
| **Process Manager + Scheduler** | Creates and kills processes, decides who runs on which core and when | Air-traffic control |
| **Memory Manager** | Gives each process its own virtual memory and maps it to physical RAM | Hotel room assignment |
| **File System** | Turns raw disk blocks into files and folders | Library catalog |
| **Device Drivers** | Translate generic kernel requests into device-specific commands | Interpreters |
| **I/O Subsystem** | Buffers, caches and handles interrupts from devices | Mailroom |
| **Network Stack** | TCP/IP, sockets, routing | Postal service |
| **Security** | Users, permissions, sandboxing, namespaces | Security guards & keycards |

**Kernel designs**

| Type | Idea | Examples | Trade-off |
|---|---|---|---|
| **Monolithic** | Everything (drivers, FS, network) runs in kernel space | Linux | Fast, but a buggy driver can crash the whole system |
| **Microkernel** | Minimal kernel; services run as user processes | Minix, QNX, seL4 | Robust, but more message-passing overhead |
| **Hybrid** | Mix of both | Windows NT, macOS (XNU) | Pragmatic middle ground |

---

## 3. CPU: Cores, Threads & Caches

<p align="center"><img src="assets/cpu-cores-cache.svg" alt="CPU cores and caches" width="850"/></p>

| Term | What it really is |
|---|---|
| **Core** | An independent processing unit with its own execution pipeline. 8 cores means 8 instruction streams **truly in parallel**. |
| **Hardware thread (SMT / Hyper-Threading)** | One core presents itself as 2 "logical CPUs". They **share** the core's execution units, filling gaps while the other thread waits (e.g. on memory). Expect **~15–30%** more throughput, not 2×. |
| **Software thread** | What your program creates (`threading.Thread`, `pthread`). The OS scheduler maps these onto hardware threads. You can have 1,000s. |
| **P-cores / E-cores** | Modern chips (Apple M-series, Intel 12th gen+) mix **Performance** cores (fast, power-hungry) and **Efficiency** cores (slow, frugal). The scheduler places work on one or the other. |
| **Clock speed** | Cycles per second (e.g. 4 GHz = 4 billion cycles/s). It is *not* the same as performance: instructions-per-cycle (IPC) matters just as much. |

**Concurrency ≠ Parallelism**

```mermaid
gantt
    title 1 core (concurrency: interleaved) vs 2 cores (parallelism: simultaneous)
    dateFormat X
    axisFormat %s
    section 1 Core
    Task A :a1, 0, 2
    Task B :b1, 2, 4
    Task A :a2, 4, 6
    Task B :b2, 6, 8
    section Core 1
    Task A :0, 4
    section Core 2
    Task B :0, 4
```

> ⚠️ **Python reality check:** CPython's **GIL** lets only one thread run Python bytecode at a time. So:
> - **I/O-bound** work (HTTP calls, DB queries) → `asyncio` / threads work well. This is FastAPI's model.
> - **CPU-bound** work (number crunching) → use `multiprocessing` (separate processes, separate GILs) or native libraries (NumPy releases the GIL).
> - Python 3.13+ ships an optional *free-threaded* build without the GIL. It is still maturing.

---

## 4. The Memory Hierarchy

<p align="center"><img src="assets/memory-hierarchy.svg" alt="Memory hierarchy" width="850"/></p>

**Why caches work: locality**

- **Temporal locality:** if you used data recently, you will probably use it again soon (loop variables).
- **Spatial locality:** if you used address X, you will probably use X+1 soon (arrays).

The CPU never fetches one byte. It fetches a **64-byte cache line**. Data laid out contiguously is therefore dramatically faster to process than data scattered in memory.

```python
# Same work, very different speed (in C/NumPy; the effect is masked in pure Python)
for i in range(N):            # row-major: walks memory sequentially → cache hits ✅
    for j in range(N): total += M[i][j]

for j in range(N):            # column-major: jumps N elements each step → cache misses ❌
    for i in range(N): total += M[i][j]
```

> **Cache hit**: data found in cache (fast). **Cache miss**: go one level down (slow). A miss all the way to RAM costs ~100× an L1 hit, and that is why "memory-bound" code is common.

---

## 5. Processes & Threads

<p align="center"><img src="assets/process-vs-thread.svg" alt="Process vs Thread" width="850"/></p>

| | **Process** | **Thread** |
|---|---|---|
| Definition | A running program plus its resources | An execution path *inside* a process |
| Memory | Own isolated address space | Shares the process's memory |
| Creation cost | Heavy (~ms) | Light (~µs) |
| Communication | IPC: pipes, sockets, shared memory | Directly through shared variables |
| Crash impact | Isolated | Can take down the whole process |
| Example | Each Chrome tab | FastAPI worker's thread pool |

Every process is tracked by the kernel in a **PCB (Process Control Block)**: PID, state, registers, program counter, memory maps, open files, priority.

**Process lifecycle**

```mermaid
stateDiagram-v2
    [*] --> New: fork() / spawn
    New --> Ready: admitted
    Ready --> Running: scheduler dispatch
    Running --> Ready: time slice expired (preempted)
    Running --> Waiting: I/O or event wait
    Waiting --> Ready: I/O complete (interrupt)
    Running --> Terminated: exit()
    Terminated --> [*]: parent reaps (wait)
```

> A **zombie** is a process that has exited but whose parent never called `wait()`. It holds only a PID entry. An **orphan** is a process whose parent died; it gets re-parented to `init`/`systemd`.

---

## 6. CPU Scheduling

With hundreds of runnable threads and a handful of cores, the **scheduler** decides who runs next. It runs on every timer interrupt (every few ms) and every time a thread blocks.

**Context switch: the cost of multitasking**

```mermaid
flowchart LR
    A[Thread A running] -->|timer interrupt| B[Save A's registers + PC to its PCB]
    B --> C[Scheduler picks Thread B]
    C --> D[Load B's registers + PC]
    D --> E[Thread B running]
    style A fill:#0a84ff,color:#fff
    style E fill:#0a84ff,color:#fff
```

A switch takes **~1–10 µs**. The hidden cost is that the new thread finds the caches and TLB full of the old thread's data. Too many threads means more time switching than working.

| Algorithm | How it works | Pro | Con |
|---|---|---|---|
| **FCFS** | First come, first served | Simple | Long job blocks everyone (convoy effect) |
| **SJF** | Shortest job first | Optimal avg wait | Needs to know job length; starves long jobs |
| **Round Robin** | Each thread gets a time slice, then goes to the back | Fair, responsive | Slice too small = switch overhead |
| **Priority** | Highest priority runs first | Urgent work first | Starvation, which "aging" fixes |
| **MLFQ** | Multiple queues; interactive jobs float up, CPU hogs sink | Adapts automatically | Complex to tune |
| **CFS / EEVDF** (Linux) | Tracks "virtual runtime"; runs whoever has had the least CPU | Fair at scale | Linux 6.6+ replaced CFS with EEVDF |

---

## 7. Virtual Memory & Paging

**The problem:** many processes, limited RAM, and none of them should be able to see each other's memory.

**The solution:** every process gets its **own fake address space** (e.g. 0 → 2⁴⁸ on 64-bit). The **MMU** (Memory Management Unit, in hardware) translates *virtual* addresses to *physical* RAM addresses using **page tables** maintained by the OS.

```mermaid
flowchart LR
    subgraph PA[Process A virtual]
        A1[Page 0]
        A2[Page 1]
        A3[Page 2]
    end
    subgraph PB[Process B virtual]
        B1[Page 0]
        B2[Page 1]
    end
    subgraph RAM[Physical RAM frames]
        F1[Frame 7]
        F2[Frame 2]
        F3[Frame 9]
        F4[Frame 4]
    end
    DISK[(Swap on disk)]
    A1 --> F1
    A2 --> F3
    A3 --> DISK
    B1 --> F2
    B2 --> F4
```

- Memory is split into fixed **pages** (usually **4 KB**; "huge pages" are 2 MB or 1 GB).
- The **TLB** is a tiny, ultra-fast cache of recent translations. A TLB miss forces a page-table walk.
- **Page fault:** the page isn't in RAM. The OS loads it from disk, then retries the instruction.

```mermaid
flowchart TD
    S[CPU accesses virtual address] --> T{In TLB?}
    T -->|Hit ~1 cycle| OK[Access RAM]
    T -->|Miss| P{Page table entry valid?}
    P -->|Yes| U[Update TLB] --> OK
    P -->|No| PF[PAGE FAULT → trap to kernel]
    PF --> V{Legal address?}
    V -->|No| SEG[Segmentation fault 💥]
    V -->|Yes| L[Load page from disk/swap into a free frame]
    L --> E[Evict a victim page if RAM is full, e.g. LRU]
    E --> R[Update page table, retry instruction] --> OK
```

**Why this matters to you**

| Concept | Practical impact |
|---|---|
| **Overcommit** | `malloc(10GB)` can "succeed" on an 8 GB machine. RAM is only assigned when pages are touched. |
| **Swap / thrashing** | When RAM is full, pages go to disk. Too much swapping leaves the system crawling while CPU sits idle. |
| **OOM Killer** (Linux) | When memory is truly exhausted, the kernel kills a process (often your biggest one). This is a common cause of Docker containers dying. |
| **Copy-on-Write** | `fork()` doesn't copy memory; parent and child share pages until one writes. That is why forking is cheap. |
| **VSZ vs RSS** | VSZ = virtual memory reserved (often huge, mostly meaningless). **RSS = actual RAM used**. Watch RSS. |

---

## 8. Concurrency: Races, Locks & Deadlocks

**Race condition:** two threads touching shared data where the result depends on timing.

```python
# counter += 1 is really THREE steps: read → add → write
# Thread A reads 5 | Thread B reads 5 | A writes 6 | B writes 6  → one increment lost ❌
with lock:            # mutex: only one thread inside at a time ✅
    counter += 1
```

| Primitive | Use when |
|---|---|
| **Mutex / Lock** | Only one thread may enter a critical section |
| **Semaphore** | Up to N threads may access a resource (e.g. a pool of 10 DB connections) |
| **Condition variable** | A thread waits until some condition becomes true (producer/consumer) |
| **Atomic operations** | Simple counters and flags, lock-free, done by CPU instructions |
| **Read-Write lock** | Many readers OR one writer |

**Deadlock:** everyone is waiting on everyone, forever.

```mermaid
flowchart LR
    T1((Thread 1)) -- holds --> L1[Lock A]
    T1 -. waits for .-> L2[Lock B]
    T2((Thread 2)) -- holds --> L2
    T2 -. waits for .-> L1
```

It requires **all four** Coffman conditions, so breaking any one prevents it:

1. **Mutual exclusion:** resources can't be shared
2. **Hold and wait:** holding one lock while requesting another
3. **No preemption:** locks can't be forcibly taken
4. **Circular wait:** a cycle of waiting → ✅ *most practical fix: always acquire locks in a global order*

---

## 9. I/O, Interrupts & File Systems

**How the CPU talks to devices**

| Method | How | Efficiency |
|---|---|---|
| **Polling** | CPU repeatedly asks "done yet?" | Wastes CPU |
| **Interrupts** | Device signals the CPU when ready; CPU runs a handler | Efficient for most I/O |
| **DMA** | Device copies data straight into RAM, then interrupts once | Best for bulk data (disk, network) |

**File system essentials (Unix model)**

```mermaid
flowchart LR
    P[open /home/shane/app.py] --> VFS[VFS layer<br/>common interface]
    VFS --> EXT[ext4 / APFS / NTFS driver]
    EXT --> DIR[Directory entry<br/>name → inode number]
    DIR --> INO[Inode<br/>size, owner, perms,<br/>block pointers]
    INO --> BLK[(Data blocks on disk)]
```

- **Inode:** metadata about a file (everything except its name). The filename lives in the directory.
- **File descriptor:** a small integer (0 = stdin, 1 = stdout, 2 = stderr) indexing a process's table of open files. In Unix, *everything is a file*: sockets, pipes, devices.
- **Page cache:** the OS keeps recently read file data in spare RAM. The second read of a file is near-instant.
- **Journaling:** writes intent to a log first, so a crash mid-write doesn't corrupt the FS.

---

## 10. End-to-End: What Happens When You Run a Program

Running `python app.py` from a terminal ties everything together:

```mermaid
sequenceDiagram
    autonumber
    participant Sh as Shell (bash)
    participant K as Kernel
    participant MMU as MMU / RAM
    participant CPU as CPU Core
    Sh->>K: fork() → child process (copy-on-write)
    Sh->>K: child calls execve(python, args)
    K->>K: Load ELF headers, create fresh address space
    K->>MMU: Map text, data, stack, shared libs (lazily, no RAM yet)
    K->>CPU: Mark process READY, scheduler dispatches it
    CPU->>MMU: First instruction → page fault → load page from disk
    CPU->>K: Python opens app.py → open()/read() syscalls
    Note over CPU: Runs in time slices, preempted every few ms
    CPU->>K: Waits on network/disk → state WAITING (core freed)
    K-->>CPU: Interrupt: I/O done → READY → RUNNING
    CPU->>K: exit(0) → memory freed, files closed
    K-->>Sh: SIGCHLD, shell calls wait() and reaps child
```

---

## 11. 🧠 Knowledge: How Much RAM Do You Need?

> All numbers are **rough working estimates** for planning. Real usage varies by OS, version and workload.

### 11.1 Everyday & developer workloads

| Workload | Typical RAM |
|---|---|
| OS idle: Linux server / Linux desktop | ~0.3–0.5 GB / ~1–2 GB |
| OS idle: Windows 11 / macOS | ~3–4 GB / ~3–5 GB |
| Browser | ~100–300 MB per tab (heavy web apps like Figma: 500 MB+) |
| VS Code + language servers | 0.5–2 GB |
| JetBrains IDE / Android Studio + emulator | 2–4 GB / 6–10 GB |
| Node / Next.js dev server | 0.5–2 GB |
| Docker Desktop + a few containers | 2–6 GB |
| Local Kubernetes (kind / minikube) | 4–8 GB |
| Postgres / Redis (local dev) | 0.1–1 GB each |
| Pandas data analysis | **5–10× the dataset size** on disk |
| 4K video editing | 16–32 GB |
| Modern AAA gaming | 16 GB minimum, 32 GB comfortable |

### 11.2 Running AI models locally

**Online models** (ChatGPT, Claude, Gemini via app or API) run on the provider's GPU clusters. Your machine only runs the client, so **~100–500 MB is enough**. RAM matters only when you **run a model yourself** (Ollama, LM Studio, llama.cpp, vLLM).

**The formula**

```
Memory ≈ (Parameters × Bytes per parameter)  +  KV cache  +  ~1–2 GB runtime overhead
```

| Precision | Bytes / param | 8B model weights |
|---|---|---|
| FP32 | 4 | ~32 GB |
| FP16 / BF16 | 2 | ~16 GB |
| INT8 (Q8) | 1 | ~8 GB |
| **INT4 (Q4)**, the usual local choice | ~0.5–0.6 | **~4.5–5 GB** |

**KV cache** (the model's working memory for the conversation) grows linearly with context length:

```
KV bytes = 2 (K and V) × layers × kv_heads × head_dim × context_tokens × bytes_per_value
Llama-3-8B at FP16:  2 × 32 × 8 × 128 × 2 B = 128 KB per token
  →  8K context ≈ 1 GB     ·     128K context ≈ 16 GB  (!)
```

**Quick sizing table (Q4 quantization, moderate context)**

| Model size | Memory to run | Comfortable machine |
|---|---|---|
| 1–4B (small / on-device) | ~2–4 GB | 8 GB laptop |
| 7–9B | ~5–7 GB | 16 GB |
| 12–14B | ~9–11 GB | 16 GB (tight) / 24–32 GB |
| 27–34B | ~18–22 GB | 32 GB |
| 70B | ~40–45 GB | 64 GB |
| ~120B MoE | ~65–75 GB | 96–128 GB |
| 400B+ | 200 GB+ | Multi-GPU server |
| **Fine-tuning** (full, FP16 + Adam) | ~16 bytes per param (8B → ~130 GB) | GPUs; use **LoRA/QLoRA** to cut this ~4–10× |

**Gotchas**

- **MoE models** (Mixture of Experts) *compute* with a fraction of their params per token, but **all params must sit in memory**. Size by *total* params, not active.
- **GPU VRAM vs system RAM:** on a PC, the model should fit in **GPU VRAM** for speed. Spilling into system RAM can cut speed by 5–20×.
- **Apple Silicon** uses **unified memory**: CPU and GPU share RAM, so a 64 GB Mac can run models that would need a 48 GB+ GPU on a PC. macOS caps GPU use at roughly 65–75% of RAM by default.
- **Speed is bound by memory bandwidth**, not compute: tokens/sec ≈ bandwidth ÷ model size. That is why a Q4 model is faster than FP16, not only smaller.

### 11.3 Recommendations

| You are… | Get |
|---|---|
| Student / web dev / light Docker | **16 GB** |
| Full-stack + Docker + IDE + 7–8B local LLM | **32 GB** |
| Serious local AI (30–70B models) | **64 GB+** (or a 24 GB+ VRAM GPU) |

> 💡 **"Free" RAM is wasted RAM.** Linux and macOS deliberately fill spare RAM with the file cache. Look at **available** (Linux `free -h`) or **memory pressure** (macOS Activity Monitor), not "free". Worry only when you see heavy swap use.

---

## 12. Cheat Sheet

| Task | Linux | macOS | Windows |
|---|---|---|---|
| CPU cores / threads | `lscpu`, `nproc` | `sysctl -n hw.ncpu` | `wmic cpu get NumberOfCores,NumberOfLogicalProcessors` |
| Memory usage | `free -h` | `vm_stat`, Activity Monitor | Task Manager → Performance |
| Live processes | `top`, `htop`, `btop` | `top`, Activity Monitor | Task Manager, `tasklist` |
| Process tree | `pstree -p` | `pstree` (brew) | Process Explorer |
| Threads of a process | `ps -T -p <PID>` | `ps -M <PID>` | Process Explorer |
| Open files / ports | `lsof -p <PID>`, `ss -tulpn` | `lsof -i` | `netstat -ano` |
| Trace syscalls | `strace -f python app.py` | `dtruss` (needs SIP off) | Process Monitor |
| Paging / swap stats | `vmstat 1` | `vm_stat 1` | Resource Monitor |
| Kill process | `kill -15 <PID>` (graceful) → `kill -9` (force) | same | `taskkill /PID <PID> /F` |

### 🔑 Ten things to remember

1. Your code never touches hardware directly; it asks the kernel via **syscalls**.
2. A **process** owns memory; **threads** share it.
3. **Cores** give real parallelism; **hyperthreads** give ~15–30% extra.
4. RAM is ~100× slower than L1 cache, so **memory layout is performance**.
5. Every address your program sees is **virtual**.
6. **Page faults** are normal; **thrashing** is not.
7. **Context switches** are not free. More threads ≠ faster.
8. **Races** come from shared mutable state. Lock it, or don't share it.
9. **Deadlocks** need a cycle, so always acquire locks in a fixed order.
10. Local LLM memory ≈ **params × bytes/param + KV cache**. Bandwidth decides speed.

---

## 📚 Further Reading

- [**Operating Systems: Three Easy Pieces**](https://pages.cs.wisc.edu/~remzi/OSTEP/), free and the best intro text
- [**What Every Programmer Should Know About Memory**](https://people.freebsd.org/~lstewart/articles/cpumemory.pdf) by Ulrich Drepper
- *Linux Kernel Development* by Robert Love
- [`man 2 syscalls`](https://man7.org/linux/man-pages/man2/syscalls.2.html): the full Linux syscall list

<div align="center">

---

[Back to index](../) · [Networking](../networking/) ➡️

⭐ *If this helped you, star the repo.*

</div>
