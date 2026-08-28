# Quick Emulator

## Overview

**QEMU (Quick Emulator)** is an open-source machine emulator and virtualizer. It provides the virtual hardware required by a virtual machine, including CPUs, memory, storage controllers, network interfaces, graphics adapters, and other devices.

When used together with **KVM**, QEMU delegates CPU execution to KVM while continuing to emulate the virtual hardware.

---

## What Does QEMU Do?

A virtual machine expects to run on a complete computer.

Besides a CPU, it also needs:

- Memory
- Storage controllers
- Hard disks
- Network interfaces
- Display adapters
- USB controllers
- PCI devices
- Firmware (BIOS or UEFI)

QEMU creates these virtual devices so that the guest operating system believes it is running on real hardware.

---

## How QEMU Works

### Without KVM

```
Guest OS
     │
    QEMU
     │
Software Emulation
     │
Physical Hardware
```

In this mode, QEMU emulates the CPU entirely in software.

Advantages:
- Can emulate different CPU architectures
- Does not require hardware virtualization

Disadvantages:
- **Much slower**
- High CPU overhead

---

### With KVM

```
Guest OS
     │
    QEMU
     │
    KVM
     │
Hardware Virtualization
     │
Physical Hardware
```

In this mode:

- QEMU emulates hardware devices.
- KVM executes CPU instructions using hardware virtualization.

This combination provides near-native performance.
=> KVM serves as an accelerator

---

## Emulation vs Virtualization

| Emulation | Virtualization |
|-----------|----------------|
| Simulates an entire computer in software | Uses the host CPU directly |
| Can run software built for another CPU architecture | Guest and host usually use the same CPU architecture |
| Slower | Faster |
| Provided mainly by QEMU | Accelerated by KVM |

For example:

- QEMU can run an ARM virtual machine on an x86 host using software emulation.
- KVM requires the guest and host to use compatible hardware virtualization features.

---

## Common QEMU Features

QEMU supports:
- Multiple CPU architectures
- Virtual disks
- Snapshots
- Virtual networking
- USB passthrough
- PCI passthrough
- Live migration (with KVM and libvirt)

---

## QEMU in Our Lab

Although we rarely execute QEMU directly, every virtual machine created with `virt-install` is ultimately launched through QEMU.

The typical workflow is:

```
virt-install
      │
      ▼
   libvirt
      │
      ▼
     QEMU
      │
      ▼
     KVM
      │
      ▼
Physical Hardware
```

As users, we interact with `virsh` and `virt-install`, while libvirt automatically manages the underlying QEMU process.

---

## Key Takeaways

- QEMU provides virtual hardware for guest operating systems.
- QEMU can emulate an entire computer by itself.
- KVM accelerates CPU execution using hardware virtualization.
- QEMU and KVM are usually used together.
- Most users interact with QEMU indirectly through libvirt.

---

## Notes

`virt-install` creates a virtual machine through libvirt, which starts a QEMU process. KVM accelerates CPU execution, while QEMU provides the virtual devices required by the guest operating system.


---

## Relationship Between QEMU and KVM

QEMU and KVM work together, but they have different responsibilities.

| Component    | Responsibility             |
| ------------ | -------------------------- |
| KVM          | CPU virtualization         |
| QEMU         | Device emulation           |
| libvirt      | Virtual machine management |
| virsh        | Command-line management    |
| virt-install | Virtual machine creation   |
