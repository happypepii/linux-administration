## Core Concept Review

### IP Address Structure

An IPv4 address consists of two parts: the **network portion** and the **host portion**, split at a point determined by the **subnet mask**.

```
IP:    172.16.0.2
Mask:  255.255.255.0   (= /24)

Binary alignment:
172.16.0    . 2
└─network─┘  └host┘
```

### CIDR Notation

`/N` means the mask has N consecutive 1-bits (counted from the left). Common mappings:

|CIDR|Mask|Usable Hosts|Typical Use|
|---|---|---|---|
|/24|255.255.255.0|254|Small LAN (used in this lab)|
|/16|255.255.0.0|65534|Large internal network|
|/8|255.0.0.0|~16.7M|Class A private range|

Usable host count formula: `2^(32-N) - 2` (subtracting the network address and broadcast address)

### RFC1918 Private Address Ranges (three classes)

|Class|Range|Equivalent CIDR|
|---|---|---|
|A|10.0.0.0 – 10.255.255.255|10.0.0.0/8|
|B|172.16.0.0 – 172.31.255.255|172.16.0.0/12|
|C|192.168.0.0 – 192.168.255.255|192.168.0.0/16|

> "Class" is a legacy term from the classful addressing era. Now that CIDR is used, the term mainly matters in that these three ranges are reserved for private networks — actual subnetting is entirely determined by CIDR, not bound by class boundaries.

---

## Lab Network Design: Why These Three Subnets

The topology deliberately places each network in a different RFC1918 class. This isn't a technical requirement — it's so that during debugging, you can immediately tell which segment a packet belongs to just by looking at the address, without checking an interface mapping table every time.

|Network|CIDR|Class|ROUTER IP|Purpose|
|---|---|---|---|---|
|`default` (libvirt NAT)|192.168.122.0/24|Class C|.10 (enp1s0)|Outbound, toward host / internet|
|`client-lan` (isolated)|172.16.0.0/24|Class B|.1 (enp2s0)|Where NTB1 lives|
|`server-lan` (isolated)|10.0.0.0/24|Class A|.1 (enp9s0)|Where WEB lives|

### Why the three subnets deliberately don't overlap

`192.168.122.0/24`, `172.16.0.0/24`, and `10.0.0.0/24` have completely different network addresses across classes, so there's no routing ambiguity. Each of ROUTER's three NICs maps cleanly to one network, with no risk of the same IP being valid on two different segments.
