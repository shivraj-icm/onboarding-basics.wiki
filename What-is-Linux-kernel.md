# What is a Linux Kernel?

The **kernel** is the central component of an operating system that manages the computer's hardware and coordinates how software interacts with it.

## Key Responsibilities of the Kernel

- **Memory Management** – Controls how memory is allocated and used.
- **CPU Time Management** – Schedules processes and manages CPU usage.
- **Disk Management** – Handles reading/writing to disk storage.
- **Task Management** – Manages processes and multitasking.
- **System Calls & Inter-Process Communication (IPC)** – Acts as a bridge between user applications and hardware-level operations.

## How It Works

When an operating system starts:
- The **kernel is the first component loaded into memory**.
- It **stays in memory** until the system shuts down.
- All other parts of the OS and user programs interact with the hardware through the kernel.

## Kernel in Action

![kernel image](https://cdn.hashnode.com/res/hashnode/image/upload/v1719844849011/f4bb226e-f319-4cb5-bfc9-c1a80401123e.png)


## Types of Kernel
1. **Monolithic** - ex- Linux
2. **Microkernel** - ex - Minix
3. **Hybrid Kernel** - ex - Windows, Macos