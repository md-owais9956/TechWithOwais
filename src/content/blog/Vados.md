---
title: "VADOS : VADER'S O.S."
description: "My journey into OS development, building VADOS from scratch."
pubDate: "2026-12-16"
heroImage: "../../assets/vados.png"
---

# Building VADOS from Scratch: A Journey into Operating System Development

*From booting a kernel to building a desktop environment — exploring the internals of a custom x86-64 operating system.*

An operating system is something most of us use every day but rarely think about building.

We boot our computers, open applications, manage files, connect to networks, and interact with graphical interfaces. All of this feels ordinary because the operating system handles the complexity behind the scenes.

But what actually happens when a computer starts without an operating system?

What does it take to manage physical memory, switch between processes, handle hardware interrupts, load executable programs, or draw a desktop directly on a framebuffer?

I wanted to explore those questions by building something of my own.

That project became **VADOS**.

VADOS is a small x86-64 operating system written from scratch in C and Assembly. It boots independently through the Limine bootloader, runs its own kernel, manages memory and processes, includes a filesystem and networking stack, and even provides a native graphical desktop environment.

It is not a Linux distribution, a Linux-based desktop, or an operating-system simulation. It has its own kernel and runs directly on the virtual hardware provided by QEMU.

Repository: [github.com/md-owais9956/VADOS](https://github.com/md-owais9956/VADOS)

---

## 1. Understanding What We Are Building

Before writing code, we need to understand what an operating system actually does.

An operating system acts as the intermediary between applications and computer hardware. It manages resources and provides services that programs can use without needing to control the hardware directly.

Some of its primary responsibilities include:

- Managing CPU execution and processes.
- Allocating and protecting memory.
- Handling hardware interrupts.
- Managing files and storage devices.
- Providing system calls to applications.
- Controlling input and output devices.
- Providing networking and user interfaces.

A simplified view looks like this:

```text
+-----------------------------+
|       User Applications     |
+-----------------------------+
|      System Call Interface  |
+-----------------------------+
|          Kernel             |
|                             |
| Process Management          |
| Memory Management           |
| Filesystem                  |
| Device Drivers              |
| Networking                  |
| Interrupt Handling          |
+-----------------------------+
|          Hardware           |
+-----------------------------+
```

The kernel is the central component. It has privileged access to hardware and manages the resources that applications depend on.

### Monolithic kernel architecture

VADOS follows a monolithic kernel design.

In a monolithic kernel, major operating-system services such as drivers, filesystems, networking, and process management execute in kernel space.

This provides direct communication between kernel subsystems, but it also means that a serious fault in privileged code can affect the entire system.

VADOS uses two privilege levels for its main execution environments:

- **Ring 0:** Kernel code with privileged access.
- **Ring 3:** User applications with restricted access.

This separation is important because an ordinary application should not be able to modify kernel memory or directly control privileged hardware.

---

## 2. Setting Up the Development Environment

VADOS targets the x86-64 architecture and uses a freestanding C and Assembly environment.

Unlike ordinary application development, kernel development cannot depend on an existing operating system to provide its runtime services.

For example, a normal C++ application can use the standard library, operating-system APIs, and an existing process environment. A kernel must implement or provide many of these facilities itself.

### Required tools

The development environment includes:

| Tool | Purpose |
|---|---|
| GCC | Compiling kernel and user programs |
| NASM | Writing x86-64 assembly |
| Make | Build automation |
| QEMU | Hardware emulation |
| Limine | Bootloader |
| xorriso | Creating bootable ISO images |
| GDB | Kernel debugging |
| OVMF | UEFI firmware emulation |

For my development environment, I used Windows 11 with WSL2 Ubuntu.

Install the required packages:

```bash
sudo apt-get update

sudo apt-get install -y \
    build-essential \
    nasm \
    xorriso \
    mtools \
    dosfstools \
    qemu-system-x86 \
    ovmf \
    gdb \
    python3 \
    git
```

Clone the repository:

```bash
git clone https://github.com/md-owais9956/VADOS.git

cd VADOS
```

Check whether the required development tools are available:

```bash
make check-env
```

Build the operating system:

```bash
make
```

Run it:

```bash
make run
```

QEMU provides a virtual machine in which we can test the operating system without requiring a physical computer.

---

## 3. Understanding the Boot Process

One of the most interesting parts of operating-system development is getting the kernel to execute in the first place.

When a computer starts, the processor does not automatically know where our kernel is or how to execute it.

The firmware initializes the machine and looks for something bootable. A bootloader then loads the kernel into memory and transfers control to it.

VADOS uses **Limine** as its bootloader.

The boot process can be simplified into the following sequence:

```text
Computer / QEMU Starts
         |
         v
      Firmware
         |
         v
      Limine
         |
         v
    Load Kernel
         |
         v
   kernel_entry
         |
         v
       kmain()
         |
         v
 Kernel Initialization
         |
         v
   Start System Services
         |
         v
  Shell / Desktop Environment
```

### What does the bootloader do?

The bootloader is responsible for preparing the environment in which the kernel can start.

In VADOS, Limine loads:

- The kernel executable.
- The initial RAM filesystem.
- The requested framebuffer information.
- The physical memory map.
- Other boot information required by the kernel.

It then transfers control to the kernel's entry point.

### Kernel entry point

The initial assembly entry point is located at:

```text
kernel/arch/x86_64/boot/entry.asm
```

It prepares the kernel's initial execution environment and calls `kmain()`.

The main initialization routine is located in:

```text
kernel/main.c
```

This function initializes the different kernel subsystems in a carefully controlled order.

A simplified illustration:

```c
void kmain(void) {
    serial_init();

    pmm_init();
    gdt_init();
    interrupts_init();

    cpu_init();
    vmm_init();
    heap_init();

    console_init();
    sched_init();
    timer_init();

    vfs_init();
    services_start();

    sched_run_idle();
}
```

This is an educational representation of the initialization sequence, not a replacement for the actual implementation. The real initialization code also handles boot information, error conditions, logging, and dependencies between subsystems.

**Important concept:** Kernel initialization order matters. For example, memory management must be initialized before subsystems can safely allocate memory dynamically.

---

## 4. CPU Architecture: GDT, IDT and Interrupts

Once the kernel starts executing, it needs to configure important processor structures.

Three concepts are particularly important:

- Global Descriptor Table (GDT)
- Interrupt Descriptor Table (IDT)
- Task State Segment (TSS)

### Global Descriptor Table

The GDT defines memory segments and privilege levels used by the processor.

Although modern 64-bit operating systems use a largely flat memory model, the GDT is still required for important processor structures and privilege transitions.

VADOS configures kernel and user-mode segments and a Task State Segment.

### Interrupt Descriptor Table

An interrupt is an event that temporarily interrupts normal CPU execution so that the processor can execute a designated handler.

Interrupts can originate from hardware devices or from processor-detected exceptions.

Examples include:

- A timer interrupt.
- A keyboard interrupt.
- A page fault.
- A division-by-zero exception.

The IDT tells the processor which handler to execute for each interrupt or exception vector.

VADOS implements handlers for all 32 architectural CPU exception vectors.

### Timer interrupts

A timer interrupt is particularly important because it allows the kernel to regain control of the CPU periodically.

VADOS configures the Programmable Interval Timer (PIT) to generate interrupts at 1 kHz.

That means the timer generates approximately 1,000 ticks per second.

These ticks are used by the scheduler to track time and manage preemption.

Relevant source directories:

```text
kernel/arch/x86_64/
    gdt/
    idt/
    interrupts/
    context/
```

---

## 5. Memory Management: Giving the Kernel Control Over RAM

Memory management is one of the most fundamental responsibilities of an operating system.

The kernel must know which physical memory regions are available, allocate memory when required, and ensure that one process cannot freely access another process's memory.

VADOS implements three major memory-management components.

### 5.1 Physical Memory Management

Physical memory management deals with actual RAM frames.

VADOS uses a bitmap-based physical memory allocator.

A bitmap is a data structure in which individual bits represent whether resources are available or occupied.

For example:

```text
Frame:  0  1  2  3  4  5  6  7
State:  1  0  0  1  1  0  0  1
```

Here, assume:

- `0` means available.
- `1` means allocated or reserved.

A physical page is 4 KiB in size.

When the kernel needs a page, the allocator searches for an available frame and marks it as allocated.

VADOS obtains the initial memory map from Limine and reserves memory regions that must not be used as free RAM.

Implementation:

```text
kernel/memory/physical/pmm.c
```

### 5.2 Virtual Memory Management

Physical memory tells us where data exists in RAM. Virtual memory provides the address spaces that software uses.

On x86-64, virtual addresses are translated into physical addresses using page tables.

VADOS implements four-level paging using:

```text
PML4
  |
  v
PDPT
  |
  v
Page Directory
  |
  v
Page Table
  |
  v
Physical Page
```

The kernel builds its own page tables instead of continuing to depend on the bootloader's page-table configuration.

It also creates separate address spaces for user processes.

This allows two processes to use the same virtual address while mapping it to different physical memory.

### 5.3 Kernel Heap

Allocating an entire page for every small object would waste memory.

To solve this, VADOS implements a kernel heap with slab allocation classes.

The allocator supports size classes ranging from 16 bytes to 2,048 bytes. Larger allocations use page-granular allocation.

For example:

```c
void *buffer = kmalloc(128);

if (buffer != NULL) {
    // Use allocated memory.

    kfree(buffer);
}
```

The example illustrates the allocation interface; the actual allocator also maintains metadata and validates frees.

VADOS includes checks for invalid and double frees, as well as heap-integrity validation.

Implementation:

```text
kernel/memory/
    physical/
    virtual/
    heap/
```

---

## 6. Processes, Threads and CPU Scheduling

A computer can run multiple applications even though a CPU core executes only one instruction stream at a time.

The operating system creates the illusion of simultaneous execution by switching between tasks.

This is the responsibility of the scheduler.

### Processes and kernel threads

VADOS supports:

- Kernel threads, which execute privileged kernel code.
- User processes, which execute in ring 3 with separate address spaces.

A user process is loaded from an ELF64 executable.

The kernel creates its address space, loads its executable segments, prepares its stack, and transfers execution to user mode.

### Round-robin scheduling

VADOS uses a preemptive round-robin scheduler with a 10 ms time slice.

Imagine three tasks:

```text
Task A
Task B
Task C
```

The scheduler gives each runnable task a turn:

```text
0 ms      10 ms      20 ms      30 ms
| Task A  | Task B   | Task C   | Task A ...
```

If a task uses its entire time slice, the scheduler can switch to another runnable task.

This is called preemption.

### Context switching

A context switch occurs when the CPU stops executing one task and resumes another.

The kernel must preserve enough execution state for the original task to continue later.

This includes the relevant register state and stack pointer.

VADOS implements the low-level context-switching mechanism in assembly:

```text
kernel/arch/x86_64/context/context.asm
```

The scheduler also updates the kernel stack and switches address spaces when required.

### Synchronization

Multiple kernel threads may need to access shared data.

Without synchronization, one thread could modify data while another is reading or updating it.

VADOS provides:

- Mutexes.
- Semaphores.
- Wait queues.
- Sleeping and waking mechanisms.

These mechanisms help coordinate execution and protect shared resources.

Implementation:

```text
kernel/scheduler/
kernel/process/
```

---

## 7. User Mode and System Calls

A kernel should not need to execute every application itself.

Instead, ordinary programs run in user mode and request privileged services from the kernel.

This is where system calls become important.

A system call is a controlled entry point through which a user application requests an operation from the operating system.

For example, a user program may need to:

- Write text to the terminal.
- Open a file.
- Read data.
- Create a process.
- Allocate memory.

VADOS implements 25 system calls through the `int 0x80` interface.

The calling convention places the system-call number in `rax` and arguments in registers.

Conceptually:

```text
User Program
     |
     v
Place syscall number and arguments
     |
     v
Execute int 0x80
     |
     v
Kernel System Call Dispatcher
     |
     v
Perform Requested Operation
     |
     v
Return Result to User Program
```

### Why validate user pointers?

A user program is not trusted to provide valid memory addresses.

If the kernel blindly dereferences an invalid user pointer, it could crash or corrupt the entire system.

VADOS validates user-memory access through routines such as `copy_from_user` and `copy_to_user`.

It also uses SMAP protections where supported.

This is an important operating-system security principle: never trust a user process merely because it requested a legitimate operation.

Implementation:

```text
kernel/syscall/
kernel/process/
userland/
```

---

## 8. Building a Filesystem

An operating system needs a way to organize and access files.

VADOS implements a Virtual Filesystem (VFS), which provides a common interface for interacting with different filesystem implementations.

The VFS allows the kernel to work with files without needing every subsystem to understand the underlying storage format.

VADOS includes:

| Filesystem | Purpose |
|---|---|
| ramfs | RAM-backed root filesystem |
| devfs | Device files under `/dev` |
| USTAR initrd | Initial filesystem contents |
| FAT32 | Persistent storage on an IDE disk |

The filesystem layout includes:

```text
/
├── bin/
├── tmp/
├── dev/
└── disk/
```

The root filesystem is backed by ramfs, while `/dev` provides device interfaces and `/disk` provides persistent FAT32 storage when a supported disk is available.

### What is a VFS?

Think of the VFS as an abstraction layer.

An application requests:

```text
Open /disk/NOTE.TXT
```

The VFS resolves the path, identifies the appropriate mounted filesystem, and dispatches the operation to that filesystem's implementation.

This means applications can use a common file interface without needing to understand FAT32 internals.

VADOS supports FAT32 read/write operations, including long file names.

Implementation:

```text
kernel/filesystem/
```

---

## 9. Writing Device Drivers

The kernel needs to communicate with physical or emulated hardware.

A device driver provides the software interface for controlling a particular device.

VADOS includes drivers for several devices:

- Framebuffer.
- PS/2 keyboard and mouse.
- Serial port.
- Programmable Interval Timer.
- CMOS real-time clock.
- ACPI.
- PCI.
- ATA storage.
- RTL8139 Ethernet.
- PC speaker.

For example, the keyboard driver receives hardware input and makes it available to the terminal and graphical interface.

The framebuffer driver provides the ability to draw pixels directly onto the display.

The ATA driver communicates with supported IDE disks.

### Why QEMU matters

Testing drivers on real hardware can be difficult.

Different machines have different hardware configurations, and a faulty kernel can crash the entire machine.

QEMU provides virtual hardware that can be configured consistently.

VADOS targets a QEMU PC-style machine with the required emulated devices.

This makes debugging and automated testing much easier.

Implementation:

```text
kernel/drivers/
```

---

## 10. Implementing Networking from the Hardware Up

Networking is another major subsystem in VADOS.

Rather than relying on an existing operating-system network stack, VADOS implements its own networking components.

The network stack includes:

```text
RTL8139 Ethernet Driver
          |
          v
       Ethernet
          |
          v
         ARP
          |
          v
         IPv4
          |
          +------ ICMP
          |
          +------ UDP
          |        |
          |        +--- DHCP
          |        |
          |        +--- DNS
          |
          +------ TCP Client
```

### Understanding the layers

**Ethernet** handles communication using network frames.

**ARP** helps discover the hardware address associated with an IPv4 address on the local network.

**IPv4** provides packet addressing and routing.

**ICMP** supports diagnostic messages, including ping.

**UDP** provides connectionless datagram communication.

**DHCP** allows the system to obtain network configuration automatically.

**DNS** resolves domain names into IP addresses.

**TCP** provides a reliable, connection-oriented transport mechanism.

VADOS implements a TCP client with connection establishment, data transfer, connection termination, and retransmission.

For example, the shell supports commands such as:

```bash
ifconfig
ping 10.0.2.2
dns example.com
http example.com
```

There are important limitations: TCP listening sockets and socket system calls for user programs are not implemented yet. Networking is currently accessed through kernel-side services, the shell, and the GUI.

Implementation:

```text
kernel/network/
kernel/drivers/network/
```

---

## 11. Building a Command-Line Shell

A shell is a command interpreter that allows users to interact with the operating system.

VADOS provides its own Imperial Shell:

```text
[IMPERIAL@VADOS] >
```

It supports:

- Command execution.
- Command history.
- Line editing.
- Tab completion.
- Quoted arguments.
- Output redirection.
- Background jobs.

Some commands to try:

```bash
help
about
version
meminfo -v
ps
ls -l /bin
ifconfig
ping 10.0.2.2
```

It also supports file redirection:

```bash
echo hello > /disk/NOTE.TXT
```

The shell is more than a visual interface. It connects users to the kernel's process, filesystem, memory, and networking services.

Implementation:

```text
kernel/shell/
kernel/tty/
```

---

## 12. Building a Native Graphical Desktop

This was one of the most interesting parts of VADOS.

Instead of launching a graphical environment from Linux or another operating system, VADOS draws its desktop directly through its own framebuffer-based GUI system.

The desktop is called the **Imperial Command Center**.

It includes:

- A graphical compositor.
- A window manager.
- Desktop icons.
- A taskbar.
- An application launcher.
- Toast notifications.
- Keyboard and mouse navigation.
- Multiple native applications.

### How does a compositor work?

A compositor combines different visual elements into a final image.

For example, a desktop might contain:

```text
+--------------------------------------+
|              Taskbar                 |
+--------------------------------------+
|                                      |
|   +----------------------------+     |
|   |       Application A        |     |
|   |                            |     |
|   +----------------------------+     |
|                                      |
|        +----------------------+      |
|        |    Application B     |      |
|        +----------------------+      |
|                                      |
+--------------------------------------+
```

Each window has its own backing surface.

When a window changes, the compositor redraws the affected screen regions instead of unnecessarily redrawing the entire display.

This is called damage tracking.

VADOS also includes a window manager that supports focusing, moving, minimizing, maximizing, and closing windows.

### Applications included

The desktop currently includes:

1. Imperial Terminal
2. Fleet Operations
3. Imperial Archives
4. Core Monitor
5. Droid Control
6. Galactic Network
7. Imperial Alerts
8. System Configuration
9. Text Editor

### Vader Mode

VADOS also includes a darker visual theme called Vader Mode.

The system supports an Imperial-inspired color palette, original visual assets, and optional PC-speaker sound effects.

The theme can be changed through the desktop settings, and settings are persisted to:

```text
/disk/VADOS.CFG
```

Implementation:

```text
gui/
```

---

## 13. Testing an Operating System

A project of this scale cannot be considered reliable just because it boots successfully.

An operating system must be tested at multiple levels because bugs in one subsystem can affect the entire machine.

VADOS uses three major testing layers.

### Host unit tests

These test selected kernel library components outside the kernel environment.

The latest recorded results include:

```text
34 passed
0 failed
```

### In-kernel self-tests

These tests execute inside the operating system itself.

They cover components such as:

- Physical memory allocation.
- Heap management.
- Paging.
- Scheduling.
- Synchronization.
- Filesystems.
- User-mode execution.
- System calls.
- Memory isolation.
- Networking.

The latest recorded results include:

```text
64 passed
0 failed
```

### QEMU integration tests

Integration tests boot the actual ISO images in QEMU and interact with the operating system.

They test the shell, user programs, filesystems, networking, desktop, keyboard, mouse, shutdown, and persistence.

The latest recorded results include:

```text
49 passed
0 failed
0 skipped
```

These results are recorded in the repository's `DEVELOPMENT_STATUS.md`, updated on December 12, 2026.

To run the tests yourself:

```bash
make test-unit
make selftest
make test-integration
```

For debugging:

```bash
make debug
```

This starts QEMU in a debugging configuration and makes GDB available for kernel debugging.

---

## 14. Understanding the Project Structure

One of the most important lessons in building a large system is keeping the code organized.

VADOS is divided into separate subsystems so that each component has a clear responsibility.

```text
VADOS/
│
├── boot/
│   └── Limine configuration
│
├── kernel/
│   ├── arch/x86_64/
│   ├── memory/
│   ├── scheduler/
│   ├── process/
│   ├── syscall/
│   ├── filesystem/
│   ├── drivers/
│   ├── network/
│   ├── tty/
│   ├── shell/
│   └── tests/
│
├── gui/
│   ├── compositor
│   ├── window manager
│   ├── widgets
│   ├── themes
│   └── applications
│
├── userland/
│   ├── libvados
│   └── programs
│
├── initrd/
├── scripts/
├── tools/
├── tests/
└── docs/
```

A useful way to explore the project is to follow a feature from its entry point to the subsystem that implements it.

For example, to understand how a user program runs, explore:

1. The ELF loader.
2. Process creation.
3. Address-space initialization.
4. User-mode entry.
5. System-call handling.
6. Process termination.

This is much more effective than trying to understand the entire kernel at once.

---

## 15. What Is Still Missing?

A serious engineering project should document its limitations instead of pretending to be complete.

VADOS is still under development.

Some of the current limitations include:

- No symmetric multiprocessing (SMP).
- No TCP listening sockets.
- No socket system calls for user programs.
- No USB support.
- No IPv6.
- No AHCI, NVMe, or virtio storage drivers.
- No user accounts or filesystem permissions.
- No full audio subsystem beyond the PC speaker.
- No clipboard or text selection in the desktop.

The project has been tested using QEMU, but real physical hardware has not been verified.

These limitations are documented in `DEVELOPMENT_STATUS.md` and provide a roadmap for future development.

---

## 16. How Can You Build Your Own Operating System?

If you want to build an operating system from scratch, I would strongly recommend approaching it incrementally.

Do not start by attempting to build a desktop environment, networking stack, and filesystem simultaneously.

Start with the smallest possible working kernel.

A reasonable learning roadmap is:

| Stage | What to implement | What you learn |
|---|---|---|
| 1 | Bootable kernel | Boot process, C and Assembly |
| 2 | Serial output | Hardware I/O and debugging |
| 3 | GDT and IDT | CPU protection and interrupts |
| 4 | Physical memory allocator | Memory management |
| 5 | Virtual memory | Paging and address translation |
| 6 | Kernel heap | Dynamic allocation |
| 7 | Timer and scheduler | Processes and context switching |
| 8 | User mode | Privilege separation |
| 9 | System calls | Kernel-user communication |
| 10 | Filesystem | Storage abstractions |
| 11 | Device drivers | Hardware interaction |
| 12 | Networking | Protocol implementation |
| 13 | Shell | User interaction |
| 14 | Graphical interface | Framebuffers and compositing |

You do not need to implement every feature in VADOS to learn operating-system development. Each stage is a meaningful project by itself.

---

## 17. Final Thoughts

VADOS started with a simple idea: instead of only using an operating system, I wanted to understand what goes into building one.

The project grew from a bootable kernel into something much larger — memory management, process scheduling, user-mode execution, filesystems, drivers, networking, a command-line shell, and eventually a graphical desktop.

The most valuable part of this project has been understanding how these systems depend on one another.

A desktop needs a framebuffer and input drivers. User programs need an executable loader and system calls. A scheduler depends on timer interrupts and context switching. A filesystem depends on storage drivers and memory management.

Operating-system development makes those relationships impossible to ignore.

There is still plenty left to implement, and that is part of the point. VADOS is an ongoing engineering project, not a claim that I have recreated every feature of a production operating system.

If you are interested in low-level programming, computer architecture, kernel development, or systems engineering, feel free to explore the source code and experiment with it.

**Explore the project:** [VADOS on GitHub](https://github.com/md-owais9956/VADOS)

*Welcome to the Dark Side.*

---

*VADOS is an unofficial, non-commercial fan project inspired by the aesthetic of a famous space-opera empire. It is not affiliated with or endorsed by Lucasfilm or Disney. Its original visual assets and text are not official Star Wars materials. VADOS is released under the MIT License.*