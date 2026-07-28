# Getting IP address in `default` network[](#getting-ip-address-in-default-network)

```
virsh net-dhcp-leases default
```

Optionally pipe to `grep` with your MAC address prefix.

# Base installation in console mode (`router`)[](#base-installation-in-console-mode-router)

See [#11 (closed)](11.md "Router install issues on h1, h3 and h4 resolved") for some extra notes and discussion about installation issues.

```
setfacl -m u:qemu:x /home/<LOGIN>  # Anything stronger will break SSH keys ;-)
setfacl -m u:qemu:rwx /home/<LOGIN>/<YOUR-DIR-WITH-HDD-IMAGES>

qemu-img create -f qcow2 -o preallocation=metadata /home/<LOGIN>/<YOUR-DIR-WITH-HDD-IMAGES>/<LOGIN>-router.qcow2 20G

virt-install \
    --name <LOGIN>-router \
    --ram 1024 \
    --disk path=/absolute/path/to/your/<LOGIN>-router.qcow2,size=20 \
    --vcpus 1 \
    --os-variant centos-stream10 \
    --network default,mac=<MAC-FROM-YOUR-RANGE> \
    --graphics none \
    --console pty,target_type=serial \
    --location /srv/nswi106/CentOS-Stream-10-_20250929.0_-x86_64-boot.iso \
    --extra-args 'console=ttyS0,115200n8' 
```

# Installation with VNC (`web`)[](#installation-with-vnc-web)

- Do not forget to create the disk first (and check permissions)
- Update with numbers and names from your ranges (see your personal Wiki)

```
virt-install \
   --name ... \
   --ram 2048 \
   --disk path=full_path,driver_type=qcow2 \
   --vcpus 1 \
   --boot uefi=off \
   --os-variant centos-stream10 \
   --network default,mac=... \
   --network network=LOGIN-srvs,mac=... \
   --graphics vnc,password=...,listen=127.0.0.1,port=... \
   --location /srv/nswi106/CentOS-Stream-10-20250929.0-x86_64-boot.iso 
```

Use SSH tunnel and your favorite VNC client.

# Libvirt basics[](#libvirt-basics)

```
virsh list (--all)
virsh net-list (--all)
virsh start <DOMAIN>
virsh autostart <DOMAIN>
virsh destroy <DOMAIN>
virsh console <DOMAIN>
```

# Attaching new network to existing guest (domain)[](#attaching-new-network-to-existing-guest-domain)

```
virsh attach-interface --domain <VIRTUAL_GUEST> --type network --source <YOUR_NETWORK> --model virtio --mac ... --live --config
```

Use `--live` for running guests, It will probably require manual initialization inside guest OS.

# Attaching another disk to existing domain[](#attaching-another-disk-to-existing-domain)

Beware of using `vdb` to connect it as another drive (your existing HDD is at `vda`).

```
virsh attach-disk --domain <VIRTUAL_GUEST> --source <PATH_TO_QCOW2> --target vdb --live --config --subdriver qcow2
```

# Next steps ...[](#next-steps-)
[[Network configuration]]