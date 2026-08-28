## Goal

- Checklist item: **Web server on WEB** with custom `index.html`
- Serve static content over HTTP from WEB, reachable from NTB1 across client-lan → ROUTER → server-lan

## Concept Notes

### Where nginx sits: L7, not L3/L4

Routing/firewalld/NAT work (ROUTER) operates at L3/L4 — getting packets from one interface to another. nginx operates at L7 (application layer) — once a packet has correctly arrived at WEB's port 80, nginx decides what to do with the HTTP request and what to send back.

This matters for testing: `ping` (ICMP) sits directly on IP (L3), parallel to TCP/UDP, and has no concept of ports. A successful `ping NTB1 → WEB` only proves:

- IP packets traverse client-lan → ROUTER → server-lan correctly (routing table)
- ROUTER's firewalld FORWARD chain permits the traffic (intra-zone `forward: yes`, since both ROUTER interfaces sit in the `internal` zone)
- The packet can return via the same path

It proves nothing about L4 (TCP handshake) or L7 (HTTP/nginx responding). The dependency chain is:

```
L7 HTTP  ──needs──>  L4 TCP  ──needs──>  L1-L3 (this is all ping verifies)
```

So "NTB1 can reach WEB's webpage" is a genuinely new test, not a restatement of the Lab 02 ping result.

### Architecture: master/worker, event-driven

- **Master process**: reads config, opens listening sockets (e.g. port 80), forks worker processes, manages their lifecycle (restart on crash, graceful restart on `reload`).
- **Worker processes**: handle actual requests. nginx uses an **event-driven** model (Linux `epoll`) rather than one thread per connection. A small, fixed number of workers (typically ≈ CPU core count) can each multiplex thousands of connections by reacting to socket readiness events, instead of blocking a dedicated thread per connection waiting on I/O. This is the main reason nginx handles high concurrency with less overhead than thread-per-connection servers.

### What nginx actually does for static content

nginx does not modify file content. Its role is:

1. Bind to a port (e.g. 80) — without this, files on disk are unreachable regardless of content
2. Parse the incoming HTTP request (method, path, headers)
3. Map the requested URL path to a file under `root`
4. Read the file and wrap it in a valid HTTP response (status code, headers)

### Config block structure

```nginx
http {
    server {
        listen 80;
        server_name _;

        location / {
            root /usr/share/nginx/html;
            index index.html;
        }
    }
}
```

|Block/directive|Meaning|
|---|---|
|`http { }`|Outermost container for all HTTP-protocol config|
|`server { }`|Represents one "site" (virtual host)|
|`listen 80;`|Which port this server block handles|
|`server_name`|Used for name-based virtual hosting (Host header matching). Not meaningfully used yet — only one site, accessed by IP|
|`location / { }`|Path-matching _rule_, not a per-file registry. `root` + `index` handle all files under that path automatically|
|`root <path>`|Filesystem directory files are served from — where static assets (html/css/js/images) actually live|
|`index index.html;`|Fallback filename when the requested path is a directory (e.g. `/`)|

**Key clarification:** additional files (e.g. `logo.png`) do **not** require additional `location` blocks — just place them under `root`; nginx maps the URL path directly. New `location` blocks are only needed when a _class_ of paths needs genuinely different handling (e.g. reverse proxy for `/api/`, a different root for `/images/`).

### Static content vs. dynamic content (reverse proxy)

nginx can serve static files directly, but cannot execute application logic. For dynamic content (e.g. a Node.js/Nuxt backend with SSR or API routes), nginx acts as a **reverse proxy** instead of a file server:

```nginx
location /api/ {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
}
```

Here nginx forwards the request to a separately-running backend process (listening on an internal port) and relays the response back — it does not read/return a file for this location. Static and proxied locations can coexist in the same server block, split by path.

_(Not implemented — noted for future exploration only, out of current course scope.)_

## Implementation

1. Placed custom `index.html` directly under `/usr/share/nginx/html/`
2. Verified locally: `curl http://localhost` on WEB
3. Opened `http` service in WEB's own firewalld zone (see Troubleshooting)
4. Verified from NTB1: `curl http://10.0.0.2`

## Troubleshooting

### Local curl succeeds, but NTB1 cannot reach WEB

**Symptom:** `curl http://localhost` works on WEB; `curl http://10.0.0.2` from NTB1 does not.

**Diagnosis:**

```bash
firewall-cmd --get-active-zones
  → FedoraServer (default), interfaces: enp1s0

firewall-cmd --zone=FedoraServer --list-all
  → services: cockpit dhcpv6-client ssh   (no http)
```

**Root cause:** ROUTER's firewalld (Lab 02) governs the **FORWARD** chain — whether ROUTER relays a packet from one interface to another. WEB has its **own, independent** firewalld instance governing the **INPUT** chain — whether WEB itself accepts an inbound connection. A packet can be correctly forwarded by ROUTER and still be dropped at WEB's own INPUT chain if the target service/port isn't allowed there. This is the same two-gatekeeper pattern as `ip_forward` + firewalld FORWARD chain in Lab 02, but at the host-firewall level: ROUTER's forward decision and WEB's own accept decision are two separate, independent policy layers on two separate machines.

**Fix:**

```bash
sudo firewall-cmd --zone=FedoraServer --add-service=http --permanent
sudo firewall-cmd --reload
```

**Verification:** `curl http://10.0.0.2` from NTB1 succeeded after the change.

## Verification

- [x] `curl http://localhost` on WEB returns custom HTML (200 OK)
- [x] WEB's `FedoraServer` zone lists `http` under `services`
- [x] `curl http://10.0.0.2` from NTB1 returns the same custom HTML
