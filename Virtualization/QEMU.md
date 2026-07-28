## What is QEMU?

QEMU is an open-source **machine emulator** and **virtual machine monitor (VMM)**.

Its primary role is to **create and manage virtual machines** by presenting a complete set of **virtual hardware** to the guest operating system.

To the guest OS, this virtual hardware appears like a real computer, including virtual CPUs (vCPUs), disks, network adapters, USB controllers, PCI devices, graphics adapters, and firmware.

---

## What QEMU does

QEMU creates and manages the virtual machine by providing:

- Virtual CPUs (vCPUs)
- Virtual disks
- Virtual network adapters
- Virtual memory map
- PCI bus
- USB controllers
- Graphics adapters
- BIOS / UEFI firmware

The guest operating system interacts with these devices exactly as it would with physical hardware.

---

## CPU execution modes

Although QEMU always provides the virtual hardware, there are **two ways** the guest CPU can be executed.

### 1. Full emulation

If the host and guest use **different CPU architectures**, QEMU emulates the guest CPU entirely in software.

Example:

```
Host : ARM64
Guest: x86-64 Windows
```

QEMU translates guest CPU instructions into host CPU instructions before they are executed.

This allows software compiled for one architecture to run on another, but performance is much slower because every instruction must be translated.

---

### 2. Hardware-accelerated virtualization (with KVM)

If the host and guest use the **same CPU architecture**, QEMU can use **[[KVM]]** for hardware acceleration.

Example:

```
Host : ARM64 Linux
Guest: ARM64 Ubuntu
```

In this mode:

- **QEMU** continues to provide the virtual hardware.
- **KVM** executes the guest CPU instructions directly using the host CPU's virtualization extensions.

This provides performance close to native execution.

---

## Relationship with KVM

QEMU and KVM have different responsibilities.

|Component|Responsibility|
|---|---|
|**QEMU**|Creates and manages the virtual machine, provides virtual hardware.|
|**[[KVM]]**|Executes guest CPU instructions using hardware virtualization.|

Together they form the Linux virtualization platform used by most virtual machines.

---

## Notes

- QEMU is a **user-space application**.
- QEMU can run **without KVM**, but CPU execution is performed entirely in software and is much slower.
- Most Linux virtual machines use **QEMU + KVM**.