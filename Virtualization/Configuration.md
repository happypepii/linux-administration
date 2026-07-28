## Domains
* Max 8GB of RAM (all together).
* Max 60GB of (actually used) disk space for all domains (VMs) (i.e. 20G virtual COW disk for each domain is okay).
* Always 1 vCPU per domain (VM).

| VM     | RAM  | vCPU | Disk | Reason                 |
| ------ | ---- | ---- | ---- | ---------------------- |
| ROUTER | 1 GB | 1    | 20G  | DNS, DHCP, Routing     |
| WEB    | 2 GB | 1    | 20G  | nginx, NFS, monitoring |
| MAIL   | 2 GB | 1    | 20G  | Postfix, Dovecot       |
| NTB1   | 2 GB | 1    | 20G  | with GUI               |
| NTB2   | 1 GB | 1    | 20G  | without GUI            |

## Networks
- *uplink* network `default`: `192.168.122.0/24`
	- NAT network managed by libvirt
	- eventually only for `router`
- `server` network `server-lan`: `10.0.54.0/24`
	- isolated Layer 2 network
	- static IP configuration on guest VMs
- `client` network `client-lan`: `172.16.54.0/24`
	- isolated Layer 2 network
	- DHCP provided by `ROUTER`

```
             Internet
                 │
             default
                 │
          +---------------+
          |    Router     |
          +---------------+
          │               │
      server-lan      client-lan
          │               │
      WEB  MAIL       NTB1 NTB2
```
