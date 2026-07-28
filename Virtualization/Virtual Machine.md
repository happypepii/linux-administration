## Overview

A **Virtual Machine (VM)** is a software-based computer that behaves like a physical machine. It runs its own operating system and applications while sharing the physical hardware with other virtual machines.

Unlike containers, each virtual machine includes its own operating system, virtual hardware, and isolated resources.

---

## How a Virtual Machine Works

A VM does not access the physical hardware directly.

Instead, a **hypervisor** provides virtual hardware such as CPUs, memory, disks, and network interfaces.

```
+-------------------------+
|      Applications       |
+-------------------------+
|    Guest Operating OS   |
+-------------------------+
|     Virtual Hardware    |
+-------------------------+
|       Hypervisor        |
+-------------------------+
|     Physical Hardware   |
+-------------------------+
```

---

## Components of a Virtual Machine

### Virtual CPU (vCPU)

A virtual processor presented to the guest operating system.

One or more vCPUs are mapped to the physical CPU by the hypervisor.

---

### Virtual Memory

Memory allocated from the host system.

The guest operating system treats it as physical RAM.

---

### Virtual Disk

A file on the host machine that acts as a hard drive.

Common formats include:
- qcow2
- raw

---

### Virtual Network Interface

A virtual network adapter connected to a virtual switch or bridge.

It allows communication with other virtual machines and external networks.

---

## Advantages

- Isolation between operating systems
- Better hardware utilization
- Easy backup and migration
- Multiple operating systems on one host
- Safe environment for testing

---

## Disadvantages

- Higher resource usage than containers
- Performance overhead
- Requires hardware virtualization support
- Management can become complex

---

## Typical Use Cases

- Server virtualization
- Software testing
- Security research
- Cloud computing
- Running different operating systems simultaneously

---

## Virtual Machine vs Physical Machine

| Physical Machine                | Virtual Machine                                  |
| ------------------------------- | ------------------------------------------------ |
| Uses physical hardware directly | Uses virtual hardware                            |
| One operating system            | Multiple guest operating systems                 |
| Dedicated resources             | Shared resources                                 |
| Hardware failures affect the OS | Virtual hardware is abstracted by the hypervisor |

---

## Key Takeaways

- A virtual machine behaves like a real computer.
- Each VM has its own operating system.
- A hypervisor manages all virtual machines.
- Virtual hardware is provided by the hypervisor rather than physical devices.

---

## Notes

In this course, every server (ROUTER, WEB, NTB1, etc.) is deployed as an independent virtual machine running on a Fedora host using KVM and libvirt.