## What is KVM?

Kernel-based Virtual Machine (KVM) is an open-source **virtualization technology built into the Linux kernel**. It enables Linux to function as a **Type 1 hypervisor** by using hardware virtualization features provided by modern CPUs (e.g., Intel VT-x, AMD-V, ARM Virtualization Extensions).

KVM is responsible for **hardware-assisted virtualization**, allowing guest operating systems to execute CPU instructions with near-native performance.

Because KVM is implemented inside the Linux kernel, it reuses existing kernel infrastructure such as process scheduling and memory management instead of implementing its own.

---

## What KVM does

- Enables hardware-assisted CPU virtualization.
- Allows Linux to function as a Type 1 hypervisor.
- Executes guest operating systems using CPU virtualization extensions.
- Integrates virtual machine execution with the Linux kernel.

---

## What KVM does **not** do

KVM is **not a complete virtualization solution**.
It does **not** emulate virtual hardware such as:
- Virtual disks
- Network adapters
- USB devices
- Graphics adapters
- BIOS/UEFI

These components are typically provided by **[[QEMU]]**.