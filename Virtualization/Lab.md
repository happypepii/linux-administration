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


| VM     | RAM  | vCPU | Disk                   | 原因                     |
| ------ | ---- | ---- | ---------------------- | ---------------------- |
| ROUTER | 1 GB | 1    | 10-15G                 | DNS、DHCP、Routing 很輕    |
| WEB    | 2 GB | 2    | 20G                    | nginx、NFS、監控           |
| MAIL   | 2 GB | 2    | Postfix、Dovecot 比較吃記憶體 | Postfix、Dovecot 比較吃記憶體 |
| NTB1   | 2 GB | 2    | 有 GUI                  | 有 GUI                  |
| NTB2   | 2 GB | 2    | 有 GUI                  | 有 GUI                  |
Step 1：先取得 Router 的 MAC Address

在 Asahi Linux（Host） 執行：

virsh domiflist router

如果你的 VM 名稱不是 router，先列出 VM：

virsh list --all

然後把 VM 名稱告訴我。

virsh domiflist 應該會輸出像：

Interface  Type      Source    Model   MAC
-------------------------------------------------------
vnet2      network   default   virtio  52:54:00:00:00:01
vnet3      network   lab        virtio  52:54:00:00:00:11

我們要的是 接在 default network 的那張 MAC。

Step 2：新增 DHCP Reservation

等確認 MAC 後，我們會執行：

virsh net-update default add ip-dhcp-host \
  "<host mac='52:54:00:00:00:01' ip='192.168.122.10'/>" \
  --live --config

其中 52:54:00:00:00:01 會換成你的實際 MAC。

--live 表示立刻生效。

--config 表示重新開機後也會保留。
Step 3：重新取得租約

之後在 Router VM：

sudo nmcli connection down "Wired connection 1"
sudo nmcli connection up "Wired connection 1"

或直接重新開機 VM。

然後確認：

ip addr show enp1s0

應該就會變成：

192.168.122.10/24