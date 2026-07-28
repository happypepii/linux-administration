This page contains configuration parameters for your virtual machines, networks etc.

This page will be regularly updated as we progress through the topics. Please, use other pages for your own notes.

## Physical host (hypervisor)

* `h4.nswi106.ms.mff.cuni.cz` (`195.113.20.243`)
* Machine `linux.ms.mff.cuni.cz` disabled (needed for another course, contact us if you need your `$HOME`)

### VNC (remote graphical display)

* `6435` to `6439` (i.e., 5 available ports)

## Your machines and networks

Hypervisors are shared, please, obey the following limits.

* Max 8GB of RAM (all together).
* Max 60GB of (actually used) disk space for all domains (VMs) (i.e. 20G virtual COW disk for each domain is okay).
* Always 1 vCPU per domain (VM).

## MAC addresses

* `52:54:00:a4:10:00` to `52:54:00:a4:10:ff` (i.e., change the last byte only)

### Networks

* _uplink_ network `default` (private): `192.168.122.0/24`
  * eventually only for `ROUTER` (connect other VMs to bypass routing issues etc.)
  * shared network, double-check your MAC addresses etc.
  * please, do not modify its configuration
    * your IP is likely to be preserved across reboots
    * use `virsh net-dhcp-leases default` to find assigned IPs
* _uplink_ network `public-all` (public)
  * public IPs, [talk to us first](https://gitlab.mff.cuni.cz/teaching/nswi106/2025/forum/-/issues/new?issue%5Btitle%5D=Public%20IP%20request&issue%5Bconfidential%5D=true), please
* _server_ network `jiangpe-srvs`: `10.0.54.0/24`
  * isolated network (already prepared and ready-to-be-used)
  * statically assigned IP addresses
* _client_ network `jiangpe-clns`: `172.16.54.0/24`
  * isolated network (prepared by yourself)
  * eventually DHCP (assign statically as stop-gap solution)

### Virtual machines

* `ROUTER`
  * VM (domain) name: `jiangpe-router`
  * IPv4 address on _default_ network: dynamically assigned (but mostly stable)
  * IPv4 address on _server_ network: `10.0.54.10`
  * IPv4 address on _client_ network: `172.16.54.10`
  * Please, [talk to us](https://gitlab.mff.cuni.cz/teaching/nswi106/2025/forum/-/issues/new?issue%5Btitle%5D=Public%20IP%20request&issue%5Bconfidential%5D=true), to get a public IP address.
* `WEB`
  * VM (domain) name: `jiangpe-web`
  * IPv4 address on _server_ network: `10.0.54.20`
* `MAIL`
  * VM (domain) name: `jiangpe-mail`
  * IPv4 address on _server_ network: `10.0.54.30`
  * Needed only for _very good_ and _excellent_ grades (otherwise e-mail services etc. will run on `WEB`)
  * Do _not_ create SMTP servers as open relays, please
* `NTB1`
  * VM (domain) name: `jiangpe-ntb1`
  * IPv4 address on _client_ network: `172.16.54.20` (assign via DHCP based on MAC address)
* `NTB2`
  * VM (domain) name: `jiangpe-ntb2`
  * IPv4 address on _client_ network: `172.16.54.30` (assign via DHCP from the "free range" pool)
  * Needed only for _very good_ and _excellent_ grades.

### Other details

* University DNS servers are `195.113.20.71` and `195.113.20.77`.
  * Do not configure your own ones as open-relay.
* SMTP servers
  * University provides `smtp1.ms.mff.cuni.cz` and `smtp2.ms.mff.cuni.cz`. Please, use sparingly.
  * Do not configure your own ones as open-relay.
* CentOS installation ISOs are in `/srv/nswi106/`.
  * Please, save shared disk space and talk to us via [issues](https://gitlab.mff.cuni.cz/teaching/nswi106/2025/forum/-/issues) if you want ISOs for other distributions.
* Default libvirt network with NAT to Internet is `default` (via `virbr0`).

## Teacher keys

Please, add this key to `root` and `teacher` accounts on all your machines.

```
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIOd347rxsLMIMLBRQ6kkvoA0XKMMj/CyRfxfR69KQwVE NSWI106 Teachers
```