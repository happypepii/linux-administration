
Corresponds to Week 4. Goal: proper firewalld zone separation (external/internal), working masquerade, functional routing finalized, and an SELinux baseline check.

---

## 1. Starting state

All three of ROUTER's NICs were sitting in the same default `FedoraServer` zone (confirmed via `firewall-cmd --get-active-zones`), which is why NTB1 ↔ WEB worked in Lab 01 without any deliberate zone config — that zone's `forward:yes` happened to allow it. This isn't the intended design (checklist requires proper external/internal separation), so it needed to be redone properly.

```bash
sudo firewall-cmd --zone=FedoraServer --list-all
```

```
target: default
interfaces: enp1s0 enp2s0 enp9s0
services: cockpit dhcpv6-client ssh
forward: yes
masquerade: no
```

## 2. Reassigning zones

Goal mapping (see `Host Management and Routing/Firewalld Zones and Policies.md` for the theory):

|Interface|New zone|
|---|---|
|`enp1s0`|`external`|
|`enp2s0`|`internal`|
|`enp9s0`|`internal`|

First attempt:

```bash
sudo firewall-cmd --zone=external --change-interface=enp1s0 --permanent
sudo firewall-cmd --zone=internal --change-interface=enp2s0 --permanent
sudo firewall-cmd --zone=internal --change-interface=enp9s0 --permanent
sudo firewall-cmd --zone=external --add-masquerade --permanent
sudo firewall-cmd --reload
```

### Issue: `enp1s0` kept reverting to `FedoraServer` after every reload

`firewall-cmd --get-active-zones` after reload showed `enp2s0`/`enp9s0` correctly in `internal`, but `enp1s0` stuck in `FedoraServer` (default) every time.

**Root cause:** NetworkManager, not firewalld, has final authority over which zone an interface reports. If a connection profile doesn't explicitly set a zone, NM re-asserts the default zone every time the connection is (re-)activated — including on `firewall-cmd --reload`. `firewall-cmd --change-interface` only changes firewalld's own momentary view, which NM then overwrites.

**Fix:**

```bash
nmcli connection show   # find the exact connection name for enp1s0 first

sudo nmcli connection modify <enp1s0-connection-name> connection.zone external
sudo nmcli connection modify <enp2s0-connection-name> connection.zone internal
sudo nmcli connection modify <enp9s0-connection-name> connection.zone internal

sudo nmcli connection up <enp1s0-connection-name>
sudo nmcli connection up <enp2s0-connection-name>
sudo nmcli connection up <enp9s0-connection-name>
```

Verified stable across repeated reloads afterward:

```bash
sudo firewall-cmd --get-active-zones
```

```
external
  interfaces: enp1s0
internal
  interfaces: enp2s0 enp9s0
```

Full writeup in `Networking/NetworkManager.md`.

## 3. Re-testing after zone separation

```bash
# NTB1 → WEB
ping 10.0.0.2   # ✅ success (intra-zone: both enp2s0/enp9s0 in `internal`, forward:yes)

# WEB → 8.8.8.8
ping 8.8.8.8    # ❌ "Packet filtered", rejected by 10.0.0.1 (ROUTER's own server-lan address)
```

### Issue: `internal → external` forwarding rejected despite `forward: yes` on `internal`

`tcpdump -i enp9s0 icmp` confirmed the packet was rejected almost instantly (~0.1ms) — consistent with an explicit firewalld denial, not a kernel-level drop. `tcpdump -i enp1s0` showed **nothing at all** — the packet never even made it to the egress interface.

**Root cause:** `internal` zone's `forward: yes` only covers **intra-zone** forwarding (traffic where both ingress and egress interfaces share the same zone). `internal → external` is **inter-zone**, which firewalld (nftables backend) governs through a separate **policy** object — not through either zone's own `forward` setting. No active policy existed yet for this direction; the built-in template that superficially matched (`gateway-lan-to-world`) was disabled and scoped to ftp/tftp only, so it wasn't suitable anyway.

**Fix — created a custom policy:**

```bash
sudo firewall-cmd --permanent --new-policy internal-to-external
sudo firewall-cmd --permanent --policy=internal-to-external --add-ingress-zone=internal
sudo firewall-cmd --permanent --policy=internal-to-external --add-egress-zone=external
sudo firewall-cmd --permanent --policy=internal-to-external --set-target=ACCEPT
sudo firewall-cmd --reload
```

Full reasoning for why a custom policy was used instead of enabling `gateway-lan-to-world` is in `Host Management and Routing/Firewalld Zones and Policies.md`.

**Result:** `ping 8.8.8.8` from WEB succeeded. `tcpdump -i enp1s0` confirmed source address correctly rewritten to `192.168.122.10` (masquerade working).

## 4. Experiment: masquerade on zone vs. policy

To confirm masquerade can live on either object:

```bash
sudo firewall-cmd --zone=external --remove-masquerade --permanent
sudo firewall-cmd --policy=internal-to-external --add-masquerade --permanent
sudo firewall-cmd --reload
```

`ping 8.8.8.8` still succeeded. Reverted back to keeping masquerade on the `external` zone (reasoning in the Firewalld notes) for the final config:

```bash
sudo firewall-cmd --policy=internal-to-external --remove-masquerade --permanent
sudo firewall-cmd --zone=external --add-masquerade --permanent
sudo firewall-cmd --reload
```

## 5. Side investigation: `ping google.com` failing

While `ping 8.8.8.8` worked from both WEB and NTB1, `ping google.com` failed with `Temporary failure in name resolution`.

### Issue: no DNS configured (not a networking bug)

```bash
resolvectl status
```

showed no upstream DNS server configured on WEB at all (`Default Route: no`, no `DNS Servers:` line). Confirmed this isn't a routing/firewall issue — ROUTER doesn't run a DNS server yet (that's Week 10). Left as expected/known behavior for now; will be revisited once ROUTER's DNS server is up and NTB1/WEB's resolvers are pointed at it.

## 6. SELinux baseline check

```bash
getenforce   # run on ROUTER, WEB, NTB1
```

All three returned `Enforcing`. This is the correct starting state — no configuration work was needed yet because nothing installed so far (routing, firewalld) falls outside SELinux's default allowlist for core system functions. Real SELinux configuration work is expected starting around Week 6 (nginx). See `Host Management and Routing/SELinux.md`.

## 7. End-of-lab status

|Checklist item|Status|
|---|---|
|Functional routing on ROUTER (finalize)|✅|
|Firewalld zones set correctly per interface/network|✅|
|SELinux configured (not just disabled) on servers|⏳ baseline confirmed (Enforcing); actual configuration work pending future services|

Verified end-to-end:

- NTB1 ↔ WEB — ✅
- WEB → Internet (ping 8.8.8.8) — ✅
- NTB1 → Internet (ping 8.8.8.8) — ✅
- DNS resolution (ping google.com) — ❌ expected failure, not yet in scope (Week 10)