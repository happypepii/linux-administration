## Overview

libvirt supports two different connection modes for managing virtual machines:

- QEMU System Mode (`qemu:///system`)
- QEMU Session Mode (`qemu:///session`)

The connection mode determines **who owns the virtual machines**, **where they are stored**, and **which features are available**.

---

## System Mode

Connection URI:

```text
qemu:///system
```

Characteristics:

- Managed by the system-wide `libvirtd` service
- Intended for system administrators
- Requires membership in the `libvirt` group (or root privileges)
- Virtual machines are available system-wide
- Supports all libvirt features
- Recommended for servers and production environments

Typical storage locations:

| Resource | Location |
|----------|----------|
| VM definitions | `/etc/libvirt/qemu/` |
| Virtual disks | `/var/lib/libvirt/images/` |
| Networks | `/etc/libvirt/qemu/networks/` |

Typical use cases:

- Multiple virtual machines
- Virtual networking
- DHCP reservations
- Bridged or NAT networking
- Shared host environments

---

## Session Mode

Connection URI:

```text
qemu:///session
```

Characteristics:

- Runs entirely as the current user
- Does not require root privileges
- Virtual machines are private to the user
- Configuration is stored inside the user's home directory
- Limited access to networking and other system resources

Typical storage locations:

| Resource | Location |
|----------|----------|
| VM definitions | `~/.config/libvirt/` |
| Virtual disks | `~/.local/share/libvirt/images/` |

Typical use cases:

- Personal experiments
- Development
- Temporary virtual machines

---

## Comparison

| Feature | System Mode | Session Mode |
|----------|-------------|--------------|
| URI | `qemu:///system` | `qemu:///session` |
| Requires root/libvirt group | ✅ | ❌ |
| VM visibility | System-wide | Current user only |
| Default storage | `/var/lib/libvirt/` | `~/.local/share/libvirt/` |
| Full networking support | ✅ | Limited |
| Suitable for servers | ✅ | ❌ |
| Suitable for personal testing | ⚠️ | ✅ |

---

## Which Mode Should I Use?

Use **System Mode** when:

- Building a server
- Creating multiple VMs
- Using virtual networks
- Configuring DHCP reservations
- Managing a persistent virtualization environment

Use **Session Mode** when:

- Experimenting with virtualization
- Running temporary VMs
- You do not have administrator privileges

For this course, **System Mode (`qemu:///system`) is used throughout all labs.**

---

## Check the Current Connection

Display the current libvirt connection.

```bash
virsh uri
```

Example output:

```text
qemu:///system
```

or

```text
qemu:///session
```

---

## Connect to a Specific URI

Specify the connection explicitly.

System mode:

```bash
virsh --connect qemu:///system list --all
```

Session mode:

```bash
virsh --connect qemu:///session list --all
```

The same option is available for other libvirt tools such as `virt-install`.

Example:

```bash
virt-install --connect qemu:///system
```

---

## Change the Default Connection

If `virsh uri` reports:

```text
qemu:///session
```

but all of your virtual machines are managed by the system instance, configure libvirt to use **System Mode** by default.

### Method 1: Environment Variable

Add the following line to `~/.bashrc`.

```bash
echo 'export LIBVIRT_DEFAULT_URI=qemu:///system' >> ~/.bashrc
```

Reload the shell.

```bash
source ~/.bashrc
```

Verify:

```bash
virsh uri
```

Expected output:

```text
qemu:///system
```

---

### Method 2: libvirt Configuration

Create (or edit):

```text
~/.config/libvirt/libvirt.conf
```

Add:

```ini
uri_default = "qemu:///system"
```

This changes the default URI for all libvirt client applications.

---

## User Permissions

To manage the system libvirt instance without using `sudo`, add your user to the `libvirt` group.

```bash
sudo usermod -aG libvirt $USER
```

Start a new login session or run:

```bash
newgrp libvirt
```

Verify the group membership.

```bash
groups
```

Example output:

```text
jiangpe wheel libvirt
```

---

## Common Pitfall

It is possible to have virtual machines in **both** System Mode and Session Mode.

For example:

```bash
virsh list --all
```

may show:

```text
(no virtual machines)
```

while

```bash
sudo virsh list --all
```

shows:

```text
router
```

This does **not** indicate a permissions problem.

Instead, the two commands are connected to different libvirt instances:

```text
virsh
    └── qemu:///session

sudo virsh
    └── qemu:///system
```

Verify the current connection:

```bash
virsh uri
sudo virsh uri
```

If the outputs differ, configure the default URI to use `qemu:///system`.