
Corresponds to Week 3 on the course schedule. Goal: build the libvirt network topology and get ROUTER, WEB, and NTB1 talking to each other.

---

## 1. Network topology

Three libvirt networks, deliberately using different RFC1918 classes for easy visual debugging (see `Networking/IPv4.md`):

| Network | Type | CIDR | ROUTER's IP |
|---|---|---|---|
| `default` | NAT | 192.168.122.0/24 | 192.168.122.10 (enp1s0) |
| `client-lan` | Isolated | 172.16.0.0/24 | 172.16.0.1 (enp2s0) |
| `server-lan` | Isolated | 10.0.0.0/24 | 10.0.0.1 (enp9s0) |

VMs:
- **ROUTER** — three NICs, one per network above
- **WEB** — one NIC on `server-lan` (10.0.0.2)
- **NTB1** — one NIC on `client-lan` (172.16.0.2)

See `Networking/libvirt Networking.md` for why isolated mode (not NAT) was chosen for `client-lan`/`server-lan`.

## 2. Static IP configuration on ROUTER (nmcli)

Set persistently via `nmcli`, not `ip addr`, so it survives reboots — see `Networking/NetworkManager.md` for why this distinction matters.

```bash
nmcli connection add type ethernet ifname enp1s0 con-name enp1s0 \
  ipv4.method manual ipv4.addresses 192.168.122.10/24 connection.autoconnect yes

nmcli connection add type ethernet ifname enp2s0 con-name enp2s0 \
  ipv4.method manual ipv4.addresses 172.16.0.1/24 connection.autoconnect yes

nmcli connection add type ethernet ifname enp9s0 con-name enp9s0 \
  ipv4.method manual ipv4.addresses 10.0.0.1/24 connection.autoconnect yes
```

WEB and NTB1 given static IPs on their respective networks the same way (10.0.0.2 and 172.16.0.2).

## 3. First connectivity test: NTB1 → WEB

```bash
# on NTB1
ping 10.0.0.2
```

**❌ Failed.** First real issue of the lab — investigated below.

### Issue: no response, then debugging revealed a rejection

`tcpdump -i enp2s0 icmp` on ROUTER showed the packet arriving but getting explicitly rejected:

```
IP 172.16.0.2 > 10.0.0.2: ICMP echo request
IP 172.16.0.2 > router: ICMP host 172.16.0.2 unreachable - admin prohibited filter
```

This `admin prohibited` message is firewalld's signature — it means the packet **reached** ROUTER and was **explicitly** rejected, as opposed to silently dropped. This distinction became the key diagnostic tool for the rest of the lab:

| Symptom | Meaning |
|---|---|
| No response at all | Packet never got far enough to be evaluated by firewalld — usually `ip_forward=0` |
| `admin prohibited` ICMP reply | Packet reached firewalld's FORWARD chain and was explicitly denied |

### Checking `ip_forward`

```bash
sudo sysctl net.ipv4.ip_forward
```
→ `0`. Confirmed as one of two independent gatekeepers a forwarded packet must pass (see `Host Management and Routing/Routing (ip_forward, netfilter chains).md` for the full two-gatekeeper model).

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-ip-forward.conf
sudo sysctl --system
```

**Result after enabling:** `ping 10.0.0.2` from NTB1 succeeded — at this point all three of ROUTER's NICs were still sitting in the same default `FedoraServer` zone (no zone separation had been configured yet), and that zone's `forward` setting happened to allow it. Proper zone separation (external/internal split) is handled in Lab 02.

### Follow-up experiment: toggling ip_forward mid-capture

To confirm the two-gatekeeper theory, `ip_forward` was toggled 1→0 while a `tcpdump` capture was running. Result exactly matched the prediction: the packet sent *before* the toggle got an `admin prohibited` reply; every packet sent *after* got no response at all — proving these are two distinct, independently-checked layers.

## 4. Testing outbound internet access (before zone separation)

```bash
# on WEB, still with all NICs in the same zone
ping 8.8.8.8
```

**❌ Failed — different failure mode this time.** `tcpdump -i enp1s0 icmp` on ROUTER showed the packet successfully reaching and leaving `enp1s0`, but with the **source address unchanged** (still `10.0.0.2`, not rewritten to ROUTER's own `192.168.122.10`).

### Issue: no masquerade configured

Traced back to a misconception: libvirt's `default` network only auto-NATs its own subnet (192.168.122.0/24). `client-lan`/`server-lan` are isolated — libvirt has no NAT rule for them at all. ROUTER has to masquerade these packets itself before they can ride along on libvirt's own NAT. Full explanation in `Networking/libvirt Networking.md`.

This was resolved as part of the zone-separation work in Lab 02, where masquerade was explicitly enabled on the `external` zone.

## 5. End-of-lab status

| Checklist item | Status |
|---|---|
| Configure libvirt networking between ROUTER, WEB, NTB1 | ✅ |
| NTB1 ↔ WEB connectivity | ✅ (with all interfaces in default zone; formalized properly in Lab 02) |
| WEB/NTB1 internet access | ⏳ carried over to Lab 02 (needs masquerade + proper zone setup) |