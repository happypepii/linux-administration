- Install Knot and/or Knot resolver (see notes [here](Installs.md))

# Knot resolver forwarding to CZ NIC public resolver[](#knot-resolver-forwarding-to-cz-nic-public-resolver)

```
...

forward:
  - subtree: "."
    servers:
      - address:
          - 193.17.47.1
        transport: tls
        hostname: odvr.nic.cz
  - ...
```

# Examples from hypervisor itself[](#examples-from-hypervisor-itself)

## `/etc/knot/knot.conf` (shortened a bit)[](#etcknotknotconf-shortened-a-bit)

```
server:
    rundir: "/run/knot"
    user: knot:knot
    automatic-acl: on
    listen: [ 127.0.0.1@53, ::1@53, 195.113.20.240@53 ]

log:
  - target: syslog
    any: info

database:
    storage: "/var/lib/knot"

zone:
  - domain: "h1.nswi106.ms.mff.cuni.cz."
    storage: /var/lib/knot/zones
    file: h1.nswi106.ms.mff.cuni.cz
```

## Zone files[](#zone-files)

```
@ IN SOA h1.nswi106.ms.mff.cuni.cz. viktor\.fuglik.matfyz.cuni.cz. (
    2025092501 ;Serial
    3600 ;Refresh
    1800 ;Retry
    604800 ;Expire
    86400 ;Minimum TTL
)

; Our name server
@ IN NS h1.nswi106.ms.mff.cuni.cz.

; Our IP
@ IN A 195.113.20.240

; Alias for ns1 as set in parent zone
ns1 IN CNAME @
```

```
$TTL 300
@ IN SOA h2.nswi106.ms.mff.cuni.cz. viktor\.fuglik.matfyz.cuni.cz. (
    2025112802 ;Serial
    3600 ;Refresh
    1800 ;Retry
    604800 ;Expire
    86400 ;Minimum TTL
)

;Name Server Information
@ IN NS h2.nswi106.ms.mff.cuni.cz.

;IP for Name Server
@ IN A 195.113.20.241
@ IN A 195.113.21.46

;A Record for IP address to Hostname
horky IN A 195.113.21.33

; ...

;NS and glue for students

LOGIN IN NS ns.LOGIN.h2.nswi106.ms.mff.cuni.cz.
ns.LOGIN IN A 195.113.21.34

;Our NS

ns1 IN A 195.113.20.241
```