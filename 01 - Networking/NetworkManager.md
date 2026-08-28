## `nmcli` vs `ip addr`: Different Layers of Control

|             | `ip addr`                                                                                                                             | `nmcli`                                                                                     |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- |
| Belongs to  | iproute2 toolset; directly manipulates the kernel's interface state                                                                   | NetworkManager's CLI; manipulates **connection profiles**                                   |
| Persistence | **Not persistent** — changes apply to the live runtime state and are overwritten on reboot or whenever NM re-activates the connection | **Persistent** — written into the connection profile, so it survives reboot / re-activation |
| Best for    | Quick debugging, checking an interface's current live state                                                                           | Anything meant to be permanent, e.g. IP address, zone, DNS                                  |

**Mental model**: `ip addr` changes "the state right now"; `nmcli` changes "what this connection should look like every time it's activated from now on." This is why, in this lab, all three of ROUTER's NIC IPs were set with `nmcli connection add` instead of plain `ip addr add`.

---

## What a Connection Profile Is

NetworkManager doesn't directly manage "NICs" — it manages **connection profiles**. A single NIC can have different profiles applied to it at different times (e.g. the same Wi-Fi card might use one profile at home and another at the office).

```bash
# List all connection profiles
nmcli connection show

# View full settings of a specific profile
nmcli connection show <profile_name>

# Activate a profile (apply it to the corresponding physical interface)
nmcli connection up <profile_name>
```

---

## Case Study: NetworkManager Overriding firewalld's Zone Assignment

### Symptom
Setting `enp1s0` to the `external` zone with `firewall-cmd --zone=external --change-interface=enp1s0 --permanent` appeared to work when immediately checked with `firewall-cmd --get-active-zones`. But running `firewall-cmd --reload` (or rebooting, or the connection being re-activated) caused `enp1s0` to revert back to the default `FedoraServer` zone.

### Root Cause
NetworkManager itself is capable of managing "which zone each NIC reports to firewalld," and it has **higher priority** than whatever `firewall-cmd --change-interface` sets. If the NM connection profile doesn't explicitly specify a zone, NM will actively tell firewalld "this NIC has no zone specified, use the default" every time the connection is activated — overwriting whatever `firewall-cmd` had previously set.

```
firewall-cmd --change-interface   ← changes firewalld's own immediate/live understanding
                                       ↑
                                 gets overwritten every time
                                 the connection is (re-)activated
                                       ↓
NetworkManager's connection.zone  ← this is the actual source of truth
```

### The Correct Fix: Write the Zone Directly Into the Connection Profile

```bash
sudo nmcli connection modify <connection_name> connection.zone external
sudo nmcli connection up <connection_name>
```

`connection.zone` is the field in a connection profile specifically responsible for telling NetworkManager "when this NIC is activated, report this zone to firewalld." Once set this way, the value persists across reloads and reboots — NM will keep reporting the same value every time, and it won't get knocked back to the default.

### How to Verify

```bash
# Check the zone assignment currently active at runtime
sudo firewall-cmd --get-active-zones

# Check what's written in the permanent config — should match the above
sudo firewall-cmd --permanent --get-active-zones
```

If these two commands disagree, it's usually a sign that "NM has knocked some NIC back to its default zone again" — go check that connection's `connection.zone` setting.

---

## `nmcli` Commands Used in This Lab (Operational Reference)

```bash
# Add a new connection with a static IP
nmcli connection add type ethernet ifname enp2s0 con-name enp2s0 \
  ipv4.method manual ipv4.addresses 172.16.0.1/24 \
  connection.autoconnect yes

# Modify the zone of an existing connection
nmcli connection modify enp2s0 connection.zone internal

# Apply the change
nmcli connection up enp2s0

# View all current settings for a connection
nmcli connection show enp2s0
```