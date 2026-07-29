## Goal

Prepare the virtualization environment used throughout the course.

At the end of this lab:
- libvirt is installed and running.
- Virtual networks are configured.
- Fedora Server installation media is ready.
- The first virtual machine (**ROUTER**) is created.
- SSH access to the VM is working.

---

## Environment

### Host
- Fedora Asahi Remix 44
- QEMU
- KVM
- libvirt

### Guest
- Fedora Server 44 (aarch64)

---

## VM Requirements

| VM | RAM | vCPU | Disk |
|-----|-----|------|------|
| ROUTER | 1 GB | 1 | 20 GB (qcow2) |

> Although the virtual disk is configured with a capacity of **20 GB**, the [[qcow2]] format uses [[Thin Provisioning]], so it only consumes host storage as data is written.

---

## Verify libvirt

List all virtual machines.

```bash
sudo virsh list --all
```

List available virtual networks.

```bash
sudo virsh net-list --all
```

Validate the virtualization environment.

```bash
sudo virt-host-validate
```

> On why `sudo` is needed => See [[libvirt]] for details about System Mode and Session Mode.

---

## Create Virtual Networks

Two virtual networks are used throughout the labs.

### `default`

Purpose:
- NAT network
- Provides Internet access to guest machines

### `client-lan`

Purpose:
- Internal isolated network
- Used for communication between client virtual machines

The **ROUTER** VM connects both networks and forwards traffic between them.

---

## Download Fedora Server ISO

Downloaded image:

- Fedora Server 44
- aarch64

Example location:

```text
$HOME/VMs/isos/Fedora-Server-dvd-aarch64-44-1.7.iso
```

---

## Create the Virtual Disk

Create the virtual disk before creating the virtual machine.

```bash
qemu-img create -f qcow2 router.qcow2 20G
```

Example location:

```text
$HOME/VMs/images/router.qcow2
```

### Verify the Disk

Display information about the image.

```bash
qemu-img info router.qcow2
```

Example output:

```text
image: router.qcow2
file format: qcow2
virtual size: 20 GiB
disk size: 196 KiB
```

Notice that:

- **Virtual size:** 20 GiB
- **Actual disk usage:** only about 196 KiB

This is possible because [[qcow2]] supports [[Thin Provisioning]].

Compare the following commands:

| Command         | Shows                                                                      |
| --------------- | -------------------------------------------------------------------------- |
| `ls -lh`        | File size reported by the filesystem                                       |
| `du -h`         | Actual allocated disk blocks                                               |
| `qemu-img info` | qcow2 metadata (virtual size, allocated space, cluster size, format, etc.) |

For a newly created qcow2 image, these commands report different information because they measure different aspects of the virtual disk.

---

## Create the ROUTER VM

Example command:

```bash
virt-install \
  --connect qemu:///system \
  --name router \
  --memory 2048 \
  --vcpus 1 \
  --cpu host-passthrough \
  --disk path=$HOME/VMs/images/router.qcow2,bus=virtio \
  --osinfo detect=on,name=fedora-unknown \
  --network network=default,model=virtio,mac=52:54:00:00:00:01 \
  --network network=client-lan,model=virtio,mac=52:54:00:00:00:11 \
  --graphics none \
  --console pty,target_type=serial \
  --cdrom $HOME/VMs/isos/Fedora-Server-dvd-aarch64-44-1.7.iso
```

---

## Common `virt-install` Options

### Disk

```bash
--disk path=$HOME/VMs/images/router.qcow2,bus=virtio
```

or

```bash
--disk size=20
```

Creates a 20 GB virtual disk.

The default disk format is [[qcow2]], which provides:

- [[Thin Provisioning]]
- [[Snapshots]]
- Efficient host disk usage

---

### Memory

```bash
--memory 1024
```

Allocates 1 GB of RAM.

Unlike virtual disks, memory is reserved while the VM is running.

> **Note**
>
> Fedora Server requires approximately **2 GB** of RAM during installation. If only **1024 MB** is allocated, the installer may fail.

> Increase the memory temporarily:

```bash
--memory 2048
```

> After installation, reduce it back to **1024 MB** to satisfy the course requirements.

```bash
virt-xml router --edit --memory memory=1024,maxmemory=1024
```

---

### vCPU

```bash
--vcpus 1
```

Allocates one virtual CPU.

The course specifies one vCPU per virtual machine. Additional vCPUs provide little benefit for the workloads in these labs.

---

### Network

```
                     Internet
                         │
                    default (NAT)
                         │
                  +--------------+
                  |    ROUTER    |
                  +--------------+
                   │            │
          server-lan        client-lan
              │                 │
         WEB     MAIL       NTB1  NTB2
```

```bash
--network network=default
```

Connects the VM to the Internet through the default NAT network.

```bash
--network network=client-lan
```

Connects the VM to the internal client network.

The ROUTER VM requires multiple network interfaces because it forwards traffic between different networks.

---

### Network Model

```bash
model=virtio
```

Uses the [[VirtIO]] paravirtualized network driver.

Advantages:

- Better performance
- Lower CPU overhead
- Native Linux support

---

### MAC Address

```bash
mac=52:54:00:00:00:01
```

Assigns a fixed MAC address to the virtual network interface.

Using fixed MAC addresses makes it easier to:

- Configure DHCP reservations
- Identify interfaces
- Maintain consistent network configurations

---

## Verify the Installation

List all virtual machines.

```bash
virsh list --all
```

Start the VM.

```bash
virsh start router
```

Connect to the serial console.

```bash
virsh console router
```

Verify that:

- The VM boots successfully.
- Fedora Server installation starts.
- Both network interfaces are detected.

---

## Configure Network Access

### Discover the MAC Address

List the network interfaces attached to the VM.

```bash
virsh domiflist router
```

Example output:

```text
Interface  Type      Source       Model   MAC
-------------------------------------------------------
vnet0      network   default      virtio  52:54:00:00:00:01
vnet1      network   client-lan   virtio  52:54:00:00:00:11
```

The interface connected to the **default** network will be used for the DHCP reservation.

---

### Configure a DHCP Reservation

Reserve a fixed IP address for the VM based on its MAC address.

```bash
virsh net-update default add ip-dhcp-host \
"<host mac='52:54:00:00:00:01' ip='192.168.122.10'/>" \
--live --config
```

Options:

- `--live` applies the change immediately.
- `--config` makes the configuration persistent after reboot.

Verify the reservation.

```bash
virsh net-dumpxml default
```

---

### Renew the DHCP Lease

Reconnect the interface inside the `router` VM.

```bash
sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"
```

Or simply reboot the VM.

Verify the assigned address.

```bash
ip addr
```

Expected output:

```text
192.168.122.10/24
```

---

## Configure SSH Access

### Copy the Public Key

Copy your public key to the VM.

```bash
ssh-copy-id jiangpe@192.168.122.10
```

---

### Configure the SSH Client

Edit:

```text
~/.ssh/config
```

Example configuration:

```text
Host router
    HostName 192.168.122.10
    User jiangpe
    IdentityFile ~/.ssh/id_ed25519
```

Now the VM can be accessed simply by running:

```bash
ssh router
```

Verify that passwordless authentication works correctly.

---

## References

- [[QEMU]]
- [[KVM]]
- [[libvirt]]
- [[virt-install]]
- [[virsh]]
- [[qcow2]]
- [[Thin Provisioning]]
- [[VirtIO]]
- [[Snapshots]]