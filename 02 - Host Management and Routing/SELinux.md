## What SELinux Actually Controls

firewalld governs the **network layer** — can a packet get in, out, or be forwarded. SELinux governs something entirely different: **which resources a given process on this machine is allowed to touch** — files, ports, sockets — regardless of standard Unix permissions.

This is a form of **Mandatory Access Control (MAC)**, layered on top of the traditional Discretionary Access Control (owner/group/rwx) that Linux normally uses.

### Why layer this on top of rwx permissions?

Traditional Unix permissions have a structural weakness: whatever a process's running user can access, the process can access too. If that process gets compromised, an attacker inherits everything that user is allowed to do.

SELinux adds a second, independent layer of **labels/contexts**. A process is only permitted to touch resources whose label matches what SELinux allows for that process type — even if standard rwx permissions would otherwise allow it.

### Concrete example (not yet encountered in this lab, but relevant going forward)

If a web server's content is placed somewhere non-standard (e.g. a user's home directory) instead of `/var/www/html/`:
- firewalld having port 80 open ✅
- Standard file permissions being correct (nginx's user can read the file) ✅
- SELinux can **still block it**, because files under a home directory carry the label `user_home_t`, and nginx is only permitted to read files labeled `httpd_sys_content_t`.

---

## What the Checklist Item Actually Means

> "SELinux configured (not just disabled) on servers"

This phrasing exists to explicitly rule out the common shortcut:

```bash
sudo setenforce 0   # switches SELinux from Enforcing to Permissive — i.e., turns off the protection
```

Flipping to `Permissive` (or fully `Disabled`) makes SELinux stop blocking anything, which "solves" whatever error you were seeing — but it's not a fix, it's removing the safeguard entirely. The requirement is: **keep SELinux in `Enforcing` mode**, and when a service gets blocked, diagnose which context/boolean is wrong and fix that specifically, rather than disabling the whole system.

---

## Current Status (baseline check)

```bash
getenforce               # runtime state: Enforcing / Permissive / Disabled
sestatus                 # more detailed status
cat /etc/selinux/config  # persisted setting — should read SELINUX=enforcing
```

All three machines (ROUTER, WEB, NTB1) confirmed `Enforcing` at the time of the Week 3/4 check-in. This is the correct starting point, and this checklist item hasn't required any hands-on configuration *yet* — because nothing has been installed so far (routing, firewalld) that SELinux would have any opinion about. Those are core system-level functions already in SELinux's default allowlist.

---

## When This Will Actually Require Work

SELinux configuration becomes concrete once services with non-default file locations, ports, or booleans are installed:

| Week | Service | Likely SELinux touchpoint |
|---|---|---|
| Week 6 | nginx web server | Content path (if non-standard), non-standard listen port |
| Week 8 | DHCP / OpenVPN | Non-standard ports |
| Week 9 | NFS | Shared directory context |
| Week 10–12 | DNS / Mail server | Service data directories, port bindings |

Useful commands to keep in mind for when that happens:

```bash
# See what a denial actually was
sudo ausearch -m avc -ts recent

# Get a human-readable explanation + suggested fix
sudo sealert -a /var/log/audit/audit.log

# Check/set a boolean (e.g. allowing httpd to make network connections)
getsebool -a | grep httpd
sudo setsebool -P httpd_can_network_connect on

# Check/fix file context labels
ls -Z /path/to/file
sudo semanage fcontext -a -t httpd_sys_content_t "/custom/path(/.*)?"
sudo restorecon -Rv /custom/path
```
