# 1. Create virtual disk for router vm
```bash
qemu-img create -f qcow2 router.qcow2 20G
```
## Validate size
```bash
jiangpe@fedora:~/VMs/images$ qemu-img info router.qcow2 
image: router.qcow2
file format: qcow2
virtual size: 20 GiB (21474836480 bytes)
disk size: 196 KiB
cluster_size: 65536
Format specific information:
    compat: 1.1
    compression type: zlib
    lazy refcounts: false
    refcount bits: 16
    corrupt: false
    extended l2: false
Child node '/file':
    filename: router.qcow2
    protocol type: file
    file length: 192 KiB (197120 bytes)
    disk size: 196 KiB

```
- virtual size: 20GB
- currently real size: 196KB

```bash
jiangpe@fedora:~/VMs/images$ ls -lh
total 196K
-rw-r--r--. 1 jiangpe jiangpe 193K Jul 27 17:49 router.qcow2
jiangpe@fedora:~/VMs/images$ du -h router.qcow2 
196K	router.qcow2

```

| 指令              | 問的是什麼？                                     |
| --------------- | ------------------------------------------ |
| `ls -lh`        | 檔案大小（file size）inode                       |
| `du -h`         | 實際占用磁碟空間（allocated blocks）                 |
| `qemu-img info` | qcow2 內部資訊（virtual size、實際資料量、cluster、格式等） |

Directory
    │
    ▼
inode
    │
    ▼
很多 filesystem blocks

## 2. architecture
```text
                    Internet
                        │
                libvirt "default"
                  (NAT network)
                        │
              router (WAN - eth0)
                    Fedora
              router (LAN - eth1)
                        │
              libvirt "lab-net"
          (Internal isolated network)
             │        │         │
            WEB      MAIL      NTB1
                         │
                       NTB2
```
- [ ] add a graph


| VM     | RAM  | vCPU | 原因                     |
| ------ | ---- | ---- | ---------------------- |
| ROUTER | 1 GB | 1    | DNS、DHCP、Routing 很輕    |
| WEB    | 2 GB | 2    | nginx、NFS、監控           |
| MAIL   | 2 GB | 2    | Postfix、Dovecot 比較吃記憶體 |
| NTB1   | 2 GB | 2    | 有 GUI                  |
| NTB2   | 2 GB | 2    | 有 GUI                  |