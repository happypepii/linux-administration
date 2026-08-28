## Overview

A **hypervisor**, also known as a **Virtual Machine Monitor (VMM)**, is software that creates and manages virtual machines (VMs).

It allocates physical hardware resources, such as CPU, memory, storage, and networking, to each virtual machine while ensuring isolation between them.

Without a hypervisor, multiple virtual machines cannot safely share the same physical hardware.

---

## Responsibilities of a Hypervisor

A hypervisor is responsible for:

- Creating and destroying virtual machines
- Allocating CPU and memory resources
- Providing virtual hardware
- Managing virtual storage and networking
- Isolating virtual machines from each other
- Scheduling virtual CPUs on physical CPUs

---

## How a Hypervisor Works

```
+----------------------------+
|        Virtual Machine      |
|  Guest OS + Applications    |
+----------------------------+
|        Virtual Machine      |
|  Guest OS + Applications    |
+----------------------------+
|         Hypervisor          |
+----------------------------+
|      Physical Hardware      |
| CPU • Memory • Disk • NIC   |
+----------------------------+
```

The hypervisor acts as a layer between the virtual machines and the physical hardware. It allows multiple operating systems to run simultaneously on a single host.

---

## Types of Hypervisors

### Type 1 (Bare-Metal)

A Type 1 hypervisor runs directly on the physical hardware.

There is no general-purpose host operating system between the hypervisor and the hardware.

Examples:
- VMware ESXi
- Microsoft Hyper-V
- Xen
- KVM

Advantages:
- Better performance
- Lower overhead
- Commonly used in data centers and cloud environments

---

### Type 2 (Hosted)

A Type 2 hypervisor runs as an application on top of an existing operating system.

```
Applications
      │
Guest Operating Systems
      │
Type 2 Hypervisor
      │
Host Operating System
      │
Physical Hardware
```

Examples:

- VirtualBox
- VMware Workstation
- Parallels Desktop

Advantages:
- Easy to install
- Suitable for desktop virtualization
- Convenient for development and testing

Disadvantages:
- Additional performance overhead
- Depends on the host operating system

---

## Hypervisor in Linux

Linux uses **KVM (Kernel-based Virtual Machine)** as its built-in hypervisor.

Unlike traditional standalone hypervisors, KVM is implemented as a kernel module inside the Linux kernel.

QEMU works together with KVM to provide complete virtual machine functionality.

---

## Hypervisor in Our Lab

Our virtualization environment is based on:

```
Asahi Host
      │
Linux Kernel
      │
KVM Hypervisor
      │
	ROUTER VM
	WEB VM
	CLIENT VM
```

Each virtual machine has its own operating system while sharing the same physical CPU, memory, and storage.

---

## Key Takeaways

- A hypervisor manages virtual machines.
- It provides virtual hardware and isolates virtual machines.
- There are two main types: Type 1 and Type 2.
- Linux uses KVM as its hypervisor.
- Every virtual machine depends on a hypervisor to access physical hardware.

---

## Notes

Although users often interact with tools such as `virsh` or `virt-install`, these tools do not run virtual machines directly. They communicate with **libvirt**, which manages **KVM**, the hypervisor responsible for executing the virtual machines.