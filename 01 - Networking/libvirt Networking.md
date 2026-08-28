## libvirt's Virtual Network Forward Modes

Per [libvirt's Virtual Networking docs](https://wiki.libvirt.org/VirtualNetworking.html), a libvirt virtual network's `<forward>` element determines how traffic leaves the virtual switch. The three scenarios relevant here:

| Mode                | Characteristics                                                                                                                                                                                                                                                         | Used In Lab For                                                                                                                                   |
| ------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| **NAT** (`default`) | Host automatically does NAT for this network's own subnet; VMs can reach the outside world and each other, but the host's external network can't initiate connections into VMs (unless port-forwarded)                                                                  | Connected to ROUTER's outbound NIC (enp1s0)                                                                                                       |
| **Routed**          | libvirt adds a route to this subnet on the host and forwards packets between the virtual network and the host's network — but does **not** do NAT/masquerading. The subnet must be externally routable (or the host itself must handle NAT/forwarding further upstream) | Not used in this lab, but conceptually this is closest to what ROUTER itself does for `client-lan`/`server-lan` once masquerade is added manually |
| **Isolated**        | Fully isolated — libvirt does **not** do any NAT or routing at all. It only provides an L2 segment so VMs attached to the same network can see each other; there's no forwarding to/from the host's other networks                                                      | `client-lan`, `server-lan`                                                                                                                        |

> Note: "Bridged to a physical NIC" is a separate libvirt mechanism (macvtap / host bridge device), not one of the three `<forward>` modes above — it wasn't used in this lab and is a different topic from virtual-network forward modes.

---

## Examples of Common Scenarios

### NAT mode example (`default`)

```xml
<network>
  <name>default</name>
  <forward mode='nat'/>
  <bridge name='virbr0' stp='on' delay='0'/>
  <ip address='192.168.122.1' netmask='255.255.255.0'>
    <dhcp>
      <range start='192.168.122.2' end='192.168.122.254'/>
    </dhcp>
  </ip>
</network>
```

`<forward mode='nat'/>` is the tell — this is what triggers libvirt to set up host-level NAT rules automatically for this subnet.

### Routed mode example

```xml
<network>
  <name>routed-example</name>
  <forward mode='route'/>
  <bridge name='virbr1' stp='on' delay='0'/>
  <ip address='192.168.50.1' netmask='255.255.255.0'/>
</network>
```

`<forward mode='route'/>` — libvirt adds a route on the host, but doesn't masquerade. Traffic in and out of this subnet would need to already be routable, or be handled by additional NAT/forwarding rules set up separately (which is conceptually the role ROUTER plays for `client-lan`/`server-lan`, just done manually with firewalld instead of a libvirt `route` forward).

### Isolated mode example (`client-lan`, `server-lan`)

```xml
<network>
  <name>client-lan</name>
  <bridge name='virbr-client' stp='on' delay='0'/>
  <ip address='172.16.0.1' netmask='255.255.255.0'/>
</network>
```

No `<forward>` element at all — this absence is what makes it isolated. There's no NAT, no routing, libvirt just provides the L2 segment and stops there.

---

## Core Misconception, Corrected: libvirt's NAT Only Covers "Its Own" Network

> I originally assumed "being on the `default` virsh net guarantees NAT" — this is wrong.

When libvirt creates the `default` network, it does automatically set up NAT rules at the **host** level (via the host's iptables/nftables), but these rules **only recognize the `default` network's own CIDR (192.168.122.0/24)**.

```
Host-level NAT (handled automatically by libvirt):
  Traffic from 192.168.122.0/24 going out → automatically masqueraded as the host's own IP → sent to the real internet

client-lan (172.16.0.0/24), server-lan (10.0.0.0/24):
  → These are isolated networks; libvirt has no knowledge of them and does not manage them
  → Packets leave with a source address of 172.16.x.x or 10.0.x.x, which the host's NAT doesn't recognize and won't process
```

**Conclusion: for machines on an isolated network to reach the internet, ROUTER must first perform its own NAT (masquerade) internally, disguising the packet as coming from ROUTER's address on the `default` network (192.168.122.10) — only then can it ride along on libvirt's NAT layer to get out.**

This is the complete picture of the "two layers of NAT" in this lab:

```
NTB1 (172.16.0.2)
   │ Layer 2 NAT: ROUTER's own firewalld masquerade (must be configured manually)
   ▼
ROUTER enp1s0 (192.168.122.10)
   │ Layer 1 NAT: handled automatically by libvirt/host (no action needed)
   ▼
Internet
```

---

## Why Isolated Networks Were Deliberately Chosen Over Two NAT Networks

- Isolated networks more closely resemble real-world internal segments (a corporate internal network typically isn't auto-NAT'd by the host/hypervisor — that's the router's own responsibility)
- Forcing yourself to handle masquerading manually is what actually builds understanding of firewalld's zone/masquerade mechanism, rather than having libvirt paper over this learning point

---

## Relevant `virsh` Commands (Operational Reference)

```bash
# List all networks
virsh net-list --all

# Inspect a network's details (NAT config, DHCP range, etc.)
virsh net-dumpxml default
virsh net-dumpxml client-lan

# Start / enable autostart on boot
virsh net-start client-lan
virsh net-autostart client-lan
```

An `isolated` network's XML definition will **not** contain a `<forward mode='nat'/>` element (which only appears for NAT networks) — this is the most direct way to confirm whether a network is isolated.