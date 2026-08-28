## Common Resource Options

### `--disk`

The `--disk` option specifies the virtual disk used by the guest.

The default disk format on most KVM/libvirt installations is **qcow2**.

**qcow2** is a **copy-on-write (CoW)** disk format, which means the disk image grows only as data is written instead of allocating its full virtual size immediately.

Example:

```bash
--disk size=20
```

A 20 GiB virtual disk does **not** immediately consume 20 GiB on the host. The image expands only as the guest stores data, up to its configured maximum size.

> **Note:** The virtual size is fixed, but the actual host disk usage grows on demand.

---

### `--vcpus`

The `--vcpus` option specifies the number of **virtual CPUs (vCPUs)** presented to the guest operating system.

Example:

```bash
--vcpus 2
```

A vCPU is **not** a dedicated physical CPU core. Instead, it is scheduled by the Linux kernel like any other process or thread.

Because of this, the total number of vCPUs assigned to all VMs may exceed the number of physical CPU cores. This practice is known as **CPU overcommitment**.

> **Note:** Allocating more vCPUs than the host has physical cores is common. However, assigning more vCPUs than a VM actually needs may reduce overall performance due to increased scheduling overhead.

---

### `--memory`

The `--memory` option specifies the amount of RAM allocated to the guest.

Example:

```bash
--memory 2048
```

Unlike virtual disks, guest memory is reserved while the virtual machine is running. A VM configured with 2 GiB of memory will typically reserve approximately 2 GiB of host RAM after it starts.

When the VM is powered off, the allocated memory is released back to the host.

> **Note:** Memory is a finite physical resource. Allocating too much RAM to virtual machines can prevent additional VMs from starting or cause the host system to run out of memory.

---

### `--network`

The `--network` option connects the virtual machine to a libvirt virtual network.

Example:

```bash
--network network=default,model=virtio
```

Common network models include:

- **virtio** – High-performance paravirtualized network adapter (recommended)
- **e1000** – Intel Gigabit Ethernet adapter for compatibility
- **rtl8139** – Legacy Realtek adapter

A virtual machine can have multiple network interfaces, each connected to a different virtual network.

> **Note:** In this course, the `virtio` model is used because it provides better performance than emulated network adapters.