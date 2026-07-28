# Kernel-based Virtual Machine

## Overview

**Kernel-based Virtual Machine (KVM)** is a virtualization technology built into the Linux kernel. It transforms the Linux kernel into a **Type 1 hypervisor**, allowing multiple virtual machines (VMs) to run on a single physical host.

KVM relies on hardware virtualization features provided by modern processors, such as **Intel VT-x** and **AMD-V**, to execute guest operating systems efficiently.

---

## How KVM Works

KVM is implemented as a set of Linux kernel modules.

When virtualization is enabled, ==each virtual machine is treated as a normal Linux process.== The Linux scheduler manages virtual CPUs (vCPUs) just like ordinary processes.

```
+----------------------------+
|     Guest Operating OS     |
+----------------------------+
|           QEMU             |
+----------------------------+
|            KVM             |
|     (Linux Kernel)         |
+----------------------------+
|  Intel VT-x / AMD-V        |
+----------------------------+
|     Physical Hardware      |
+----------------------------+
```

**KVM provides CPU virtualization, while QEMU provides the virtual hardware required by the guest operating system.**

---

## KVM Architecture

```
Applications
      │
virsh / virt-install
      │
libvirt
      │
QEMU
      │
KVM
      │
Linux Kernel
      │
CPU Hardware Virtualization
```

Each layer has a different responsibility:

- **KVM** provides CPU virtualization.
- **QEMU** emulates virtual hardware.
- **libvirt** manages virtual machines.
- **virsh** and **virt-install** are user tools.

---

## Why KVM Needs QEMU

KVM virtualizes the CPU, but it does **not** emulate hardware devices.

A virtual machine also needs:

- Virtual disks
- Virtual network cards
- Virtual memory
- Virtual graphics
- USB controllers
- PCI devices

These components are provided by **QEMU**.

```
Without QEMU

Guest OS
    │
   KVM
    │
CPU only

----------------------------

With QEMU

Guest OS
    │
 QEMU
    │
  KVM
    │
Hardware Virtualization
```

Together, KVM and QEMU provide a complete virtualization platform.

---

## Advantages

- Near-native performance
- Built into the Linux kernel
- Open source
- Supports live migration
- Supports snapshots
- Integrates with libvirt

---

## Limitations

- Requires hardware virtualization support
- Linux host only
- Depends on QEMU for device emulation

---

## KVM in Our Lab

Our virtualization environment uses:

```
Asahi Host
      │
Linux Kernel
      │
KVM
      │
QEMU
      │
libvirt
      │
ROUTER
WEB
NTB1
```

Each guest operating system runs as a Linux process while sharing the host's physical hardware.

---

## Key Takeaways

- KVM is built into the Linux kernel.
- KVM turns Linux into a Type 1 hypervisor.
- KVM virtualizes CPUs using Intel VT-x or AMD-V.
- Every virtual machine is managed as a Linux process.
- KVM provides CPU virtualization, while QEMU provides virtual hardware.
- KVM and QEMU are almost always used together.

---

## Notes

KVM is responsible for running virtual machines efficiently using hardware-assisted virtualization. However, KVM alone is not enough to create a usable VM because it does not provide virtual devices. In practice, every KVM virtual machine is launched together with QEMU, while libvirt provides a unified management interface through tools such as `virsh` and `virt-install`.

---
## Relationship to Other Components
| Component       | Relationship                                 |
| --------------- | -------------------------------------------- |
| Virtual Machine | KVM runs virtual machines.                   |
| Hypervisor      | KVM is the Linux hypervisor.                 |
| QEMU            | QEMU provides device emulation for KVM.      |
| libvirt         | libvirt manages KVM virtual machines.        |
| virsh           | `virsh` communicates with libvirt.           |
| virt-install    | `virt-install` creates KVM virtual machines. |
