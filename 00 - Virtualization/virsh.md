## Overview

**virsh** is the command-line interface (CLI) for **libvirt**. It allows users to create, manage, monitor, and configure virtual machines and other virtualization resources from the terminal.

Instead of communicating directly with QEMU or KVM, `virsh` sends commands to **libvirt**, which performs the requested operations.

---

## Architecture

```
User
  │
  ▼
virsh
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

`virsh` is a client application. It does not run virtual machines itself.

---

## Common Resource Types

`virsh` can manage several types of resources:
- Virtual machines (domains)
- Virtual networks
- Storage pools
- Storage volumes
- Snapshots
- Interfaces

The most commonly managed resource is a **domain**, which is libvirt's term for a virtual machine.

---

## Common Commands

### List Virtual Machines

Show running VMs:

```bash
virsh list
```

Show all VMs:

```bash
virsh list --all
```

---

### VM Lifecycle

Start a VM:

```bash
virsh start router
```

Gracefully shut down a VM:

```bash
virsh shutdown router
```

Force power off a VM:

```bash
virsh destroy router
```

Reboot a VM:

```bash
virsh reboot router
```

Suspend a VM:

```bash
virsh suspend router
```

Resume a VM:

```bash
virsh resume router
```

---

### Connect to a VM Console

```bash
virsh console router
```

Exit the console:

```
Ctrl + ]
```

---

### Inspect a VM

Display VM information:

```bash
virsh dominfo router
```

Display VM XML configuration:

```bash
virsh dumpxml router
```

Display network interfaces:

```bash
virsh domiflist router
```

Display IP addresses (requires guest agent or DHCP leases):

```bash
virsh domifaddr router
```

---

### Network Management

List virtual networks:

```bash
virsh net-list --all
```

Start a network:

```bash
virsh net-start default
```

Stop a network:

```bash
virsh net-destroy default
```

Enable automatic startup:

```bash
virsh net-autostart default
```

---

## Persistent vs Running Configuration

libvirt distinguishes between:

- **Persistent configuration** – Stored on disk and used after reboot.
- **Running configuration** – Currently active in memory.

Some changes affect only the running VM, while others modify the persistent XML configuration.

---

## Advantages

- Lightweight and scriptable
- Supports automation
- Provides full access to libvirt features
- Available on most Linux distributions
- Suitable for both local and remote management

---

## Relationship to Other Components

| Component | Relationship |
|-----------|--------------|
| Virtual Machine | `virsh` manages VM lifecycle. |
| Hypervisor | `virsh` communicates with the hypervisor through libvirt. |
| KVM | Executes the virtual machine. |
| QEMU | Provides the virtual hardware. |
| libvirt | `virsh` is the command-line client for libvirt. |
| virt-install | Creates new virtual machines using libvirt. |

---

## Key Takeaways

- `virsh` is the command-line client for libvirt.
- It manages virtual machines, networks, and storage resources.
- `virsh` does not interact directly with KVM or QEMU.
- Most VM management tasks can be performed using `virsh`.

