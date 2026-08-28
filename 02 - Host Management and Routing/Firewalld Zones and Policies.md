## Core Mental Model

A **[zone](https://firewalld.org/documentation/concepts.html)** is an attribute attached to an **interface on ROUTER**, not to a network segment, and not to a remote machine (NTB1/WEB). Each of ROUTER's NICs is assigned exactly one zone:

|Interface|Zone|Connects To|
|---|---|---|
|`enp1s0`|`external`|`default` network (192.168.122.0/24) → host → internet|
|`enp2s0`|`internal`|`client-lan` (172.16.0.0/24) → NTB1|
|`enp9s0`|`internal`|`server-lan` (10.0.0.0/24) → WEB|

A zone bundles two independent things:

- **services** — what's allowed to reach _this machine itself_ through this interface (relevant to the `INPUT` chain — see `Routing.md`)
- **forward** — whether traffic is allowed to be _forwarded_ through this interface to another interface (relevant to the `FORWARD` chain)

---

## Final Architecture Diagram

```mermaid
flowchart LR
    NTB1["NTB1<br/>172.16.0.2"]
    WEB["WEB<br/>10.0.0.2"]
    NET["Internet"]

    subgraph ROUTER["ROUTER (one firewalld instance)"]
        direction LR
        E1["enp2s0<br/>zone: internal"]
        E2["enp9s0<br/>zone: internal"]
        E3["enp1s0<br/>zone: external<br/>masquerade: on"]
    end

    NTB1 -->|"ingress<br/>internal: forward allowed?"| E1
    WEB -->|"ingress<br/>internal: forward allowed?"| E2

    E1 <-->|"internal → internal<br/>same zone, allowed by default, no masquerade"| E2

    E1 -->|"egress<br/>internal → external"| E3
    E2 -->|"egress<br/>internal → external"| E3
    E3 -->|"external: masquerade on<br/>→ rewrite source address"| NET
```

Reading notes:

- Nodes only appear for ROUTER's own NICs — NTB1/WEB/Internet are external endpoints, not zones.
- Each arrow represents an ingress or egress event on a specific NIC; the label says what gets checked at that point.
- `enp2s0 <-> enp9s0` is drawn bidirectional because that's the intra-zone path (client-lan ↔ server-lan) that needed to be opened.

---

![[Pasted image 20260810125622.png]]
## Direction Matters: Two Separate Checks Per Forwarded Packet

firewalld evaluates forwarding in two independent steps, each looking at a **different interface**:

1. **Filter (forward allowed?)** — checked against the zone of the **ingress** interface (the one the packet arrived on)
2. **Masquerade (rewrite source address?)** — checked against the zone of the **egress** interface (the one the packet is about to leave through)

```
NTB1 → Internet:
  packet enters enp2s0 (internal zone) → check: does internal allow forward? yes → continue
  packet exits enp1s0 (external zone)  → check: does external have masquerade on? yes → rewrite source IP

NTB1 → WEB:
  packet enters enp2s0 (internal zone) → check: does internal allow forward? yes → continue
  packet exits enp9s0 (internal zone)  → check: does internal have masquerade on? usually not, and not needed → forward unchanged
```

The same zone name (`internal`) on different interfaces gets checked for different things depending on whether it's the ingress or egress side of that particular packet's journey.

---

## Three Traffic-Direction Rules (instead of thinking in zone→zone arrows)

|Direction|Crosses zones?|What's needed|
|---|---|---|
|NTB1 ↔ WEB (client-lan ↔ server-lan)|No (both `internal`)|Allowed by default via `forward: yes` on the shared zone — no extra config|
|NTB1/WEB → Internet (internal → external)|Yes|Needs `forward` allowed **and** masquerade enabled on the external side, **and** a policy permitting internal → external (see below)|
|Internet → NTB1/WEB (external → internal)|Yes|Deliberately **left closed** unless a service needs to be exposed publicly (e.g. WEB later becoming a public site)|

---

## `firewalld` Principles (per official docs) — and where they actually live in config

1. Traffic ingresses one and only one zone
2. Traffic egresses one and only one zone
3. A zone defines a level of trust
4. **Intra-zone (within the same zone) is allowed by default**
5. **Inter-zone (zone to zone) is denied by default**

Principles 4 and 5 are consequences of principle 3, and they're not abstract — they map directly onto concrete config fields:

- Principle 4 → the zone's own `forward` option (`internal` zone has `forward: yes`, which is exactly why NTB1 ↔ WEB works without any policy)
- Principle 4 is configurable via `--remove-forward`
- Principle 5 → requires an explicit **policy** object (`internal → external` needed one to be created manually)

> Earlier misconception, corrected: "intra-zone allowed by default" is not some special hidden mechanism — it's the literal `forward: yes` field on that zone. If `forward` were set to `no`, intra-zone forwarding would be blocked too, even with both interfaces in the same zone.

---

## Why the Built-In `gateway-lan-to-world` Policy Wasn't Used

firewalld ships several pre-built policy templates (`firewall-cmd --get-policies`). The one that superficially matches this lab's need:

```
gateway-lan-to-world (disabled)
  disable: yes
  priority: 1000
  target: ACCEPT
  ingress-zones: internal home trusted
  egress-zones: external public
  services: ftp tftp
```

It was **not** used, for three reasons:

1. **Scope mismatch** — this template is specifically for internal networks reaching the outside world _via FTP/TFTP_, not general-purpose outbound traffic (HTTP, DNS, ICMP, etc.).
2. **Would require heavy modification** — to make it useful here, `services` would need to be cleared or rewritten entirely, at which point the config no longer matches what the name implies. That's a maintenance trap, especially for wiki-quality documentation where the name should describe the content.
3. **A custom policy is cheaper and clearer** — four commands, empty `services` (meaning "no service restriction, forward everything"), name and content match exactly what it does.

### The custom policy that was created instead

```bash
sudo firewall-cmd --permanent --new-policy internal-to-external
sudo firewall-cmd --permanent --policy=internal-to-external --add-ingress-zone=internal
sudo firewall-cmd --permanent --policy=internal-to-external --add-egress-zone=external
sudo firewall-cmd --permanent --policy=internal-to-external --set-target=ACCEPT
sudo firewall-cmd --reload
```

|Command|What it does|
|---|---|
|`--new-policy internal-to-external`|Creates a new policy object with a self-describing name|
|`--add-ingress-zone=internal`|This policy governs traffic entering from the `internal` zone|
|`--add-egress-zone=external`|...that's headed out through the `external` zone|
|`--set-target=ACCEPT`|Matching traffic is accepted outright (unlike the default zone target, which denies with an explicit rejection)|

`services:` was left empty deliberately — an empty list means _no service restriction_, so ICMP, DNS, HTTP, etc. all pass through this policy without needing to be added one by one.

---

## `masquerade` Can Live on Either the Zone or the Policy — Experimentally Verified

Both of these achieve the same effect for `internal → external` traffic:

```bash
# Option A: masquerade on the zone (used in this lab)
sudo firewall-cmd --zone=external --add-masquerade --permanent

# Option B: masquerade on the policy
sudo firewall-cmd --policy=internal-to-external --add-masquerade --permanent
```

Tested by disabling it on the zone and enabling it on the policy instead — `ping 8.8.8.8` from WEB still succeeded, confirming both are equally valid.

**Chosen approach: keep masquerade on the `external` zone.** Reasoning: masquerade is conceptually tied to "this interface is the trust boundary going out," so it reads more naturally sitting on the zone itself. If more inter-zone policies are added later (e.g. `internal → dmz`), each would need masquerade set individually if it lived on the policy — keeping it on the zone avoids repeating that.

---

## Diagnosing an `admin prohibited` Rejection

When a forwarded ICMP packet gets rejected, `tcpdump` shows something like:

```
IP 10.0.0.2 > dns.google: ICMP echo request
IP router > 10.0.0.2: ICMP host dns.google unreachable - admin prohibited filter
```

The near-zero delay (~0.1ms) between the request and the rejection is the signature of this being an **explicit firewalld denial** (not a silent kernel-level drop, which would produce no response at all — see `Routing.md` for that distinction). To find _which_ rule/policy is responsible:

```bash
sudo firewall-cmd --get-active-zones          # confirm interface → zone mapping
sudo firewall-cmd --zone=internal --list-all  # confirm forward:yes on the ingress zone
sudo firewall-cmd --list-all-policies         # look for a policy covering ingress-zone → egress-zone, and check its 'disable' / 'target'
```

In this lab's case, the culprit was simply: no active policy existed yet covering `internal → external` (the built-in `gateway-lan-to-world` was disabled and scoped to ftp/tftp only) — resolved by creating `internal-to-external` as above.

---

## Useful Verification Commands Reference

```bash
# Which zone is an interface currently in?
sudo firewall-cmd --get-zone-of-interface=enp2s0

# Does a zone allow forwarding?
sudo firewall-cmd --zone=internal --query-forward

# Does a zone expose a given service (INPUT chain)?
sudo firewall-cmd --zone=internal --query-service=ssh

# Full zone dump
sudo firewall-cmd --zone=internal --list-all

# Full policy dump
sudo firewall-cmd --list-all-policies

# Compare runtime vs permanent config — these should match after a reload
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --permanent --get-active-zones
```

