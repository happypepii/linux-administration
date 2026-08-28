## Overview

**virt-install** is a command-line tool for creating virtual machines using **libvirt**.

Instead of manually writing a virtual machine configuration, `virt-install` generates the necessary libvirt XML definition and starts the installation process automatically.

It is commonly used for creating KVM virtual machines from ISO images, network installations, or cloud images.

---

## How virt-install Works

```
User
  │
  ▼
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

`virt-install` does not create virtual machines directly. It sends a request to **libvirt**, which generates the VM configuration and launches QEMU with KVM.

---

## Installation Workflow

A typical VM creation process consists of the following steps:

1. Specify the VM configuration.
2. Create a libvirt domain definition.
3. Allocate storage.
4. Configure networking.
5. Boot from the installation media.
6. Install the guest operating system.

After installation, the VM becomes a persistent libvirt domain and can be managed using `virsh`.

---

## Common Options

| Option | Description |
|---------|-------------|
| `--name` | Name of the virtual machine |
| `--memory` | Memory size (MiB) |
| `--vcpus` | Number of virtual CPUs |
| `--disk` | Virtual disk configuration |
| `--network` | Network configuration |
| `--os-variant` | Guest operating system type |
| `--graphics` | Graphics configuration |
| `--console` | Configure text console |
| `--location` | Network installation source |
| `--cdrom` | Installation ISO image |
| `--import` | Import an existing disk image |
[[Note for options]]

---

## Example

Create a VM from an ISO image:

```bash
virt-install \
  --name router \
  --memory 2048 \
  --vcpus 2 \
  --disk size=20 \
  --cdrom Fedora-Server.iso \
  --network network=default \
  --graphics none
```

This command:
- Creates a VM named `router`
- Allocates 2 GiB of RAM
- Assigns 2 virtual CPUs
- Creates a 20 GiB virtual disk
- Boots from the Fedora installation ISO
- Connects the VM to the default virtual network
- Uses a text console instead of graphical output

---

## Common Installation Methods

### ISO Installation

Install from a local ISO image.

```bash
--cdrom Fedora.iso
```

---

### Network Installation

Install from an online installation tree.

```bash
--location https://...
```

---

### Import an Existing Disk

Use an existing virtual disk without reinstalling the operating system.

```bash
--import
```

---

## Relationship to libvirt

`virt-install` is a client application for libvirt.

Its primary responsibilities are:

- Collect installation parameters
- Generate the libvirt XML configuration
- Request libvirt to create the VM
- Start the installation process

Once the VM has been created, `virt-install` is typically no longer needed. Ongoing management is performed using `virsh`.

---

## Relationship to Other Components

| Component | Relationship |
|-----------|--------------|
| Virtual Machine | Creates new virtual machines. |
| Hypervisor | Uses the hypervisor through libvirt. |
| KVM | Provides hardware-assisted virtualization. |
| QEMU | Runs the virtual machine. |
| libvirt | `virt-install` uses libvirt to create and configure VMs. |
| virsh | Used to manage the VM after it has been created. |

---

## Advantages

- Simple command-line interface
- Automatically generates libvirt XML
- Supports unattended installations
- Integrates with libvirt
- Suitable for automation and scripting

---

## Key Takeaways

- `virt-install` creates virtual machines through libvirt.
- It simplifies the VM installation process.
- It automatically generates the libvirt domain definition.
- After a VM is created, `virsh` is typically used for day-to-day management.

---

## Notes

`virt-install` is used only when creating a new virtual machine. After the operating system is installed, switch to `virsh` for routine management tasks such as starting, stopping, and inspecting virtual machines.
