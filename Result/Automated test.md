Overview: :green_square::green_square::green_square::green_square::green_square::green_square::green_square::green_square::red_square::red_square::red_square::white_large_square::white_large_square::white_large_square::white_large_square:

(This page is updated on daily basis. Please, use other pages for your own notes.)

The tests do not correspond 1:1 to your checklist but we will try to add checking of the most important features as we progress through the course.

:white_check_mark: **router: domain is running** (passed)

:white_check_mark: **web: domain is running** (passed)

:x: **mail: domain is running** (failed)

```
-- Expecting domain to be running --
actual   : unknown
expected : running
--
```

:white_check_mark: **router: got IP address on default network** (passed)

:white_check_mark: **router: user root with our SSH key** (passed)

:white_check_mark: **router: pings web** (passed)

↷ **router: pings mail** (skipped)

Following requirement not met: mail domain is running

:white_check_mark: **router: pings machine with e-mail service** (passed)

:white_check_mark: **web: user root with our SSH key through router machine** (passed)

↷ **mail: user root with our SSH key through router machine** (skipped)

Following requirement not met: ping MAIL from ROUTER machine

:white_check_mark: **e-mail: user root with our SSH key through router machine** (passed)

:white_check_mark: **router: user teacher with our SSH key** (passed)

:white_check_mark: **router: correct hostname** (passed)

:white_check_mark: **web: correct hostname** (passed)

:white_check_mark: **web: only address from srvs network assigned** (passed)

:white_check_mark: **web: pings router** (passed)

:white_check_mark: **web: pings linux.ms via IP address** (passed)

:white_check_mark: **web: pings linux.ms via DNS name** (passed)

:white_check_mark: **network: client network exists** (passed)

:white_check_mark: **network: client network has bare configuration** (passed)

:x: **ntb1: domain is running** (failed)

```
-- Expecting domain to be running --
actual   : shut off
expected : running
--
```

↷ **router: pings ntb1** (skipped)

Following requirement not met: ntb1 domain is running

↷ **ntb1: user root with our SSH key through router machine** (skipped)

Following requirement not met: ping NTB1 from ROUTER machine

↷ **ntb2: domain is running** (skipped)

Following requirement not met: ntb1 domain is running

↷ **router: pings ntb2** (skipped)

Following requirement not met: ntb2 domain is running

↷ **ntb2: user root with our SSH key through router machine** (skipped)

Following requirement not met: ping NTB2 from ROUTER machine

↷ **ntb2: distribution other than CentOS used** (skipped)

Following requirement not met: connect to NTB2 as root using teacher key (ROUTER as a jump host)

↷ **ntb2: non Fedora-based distribution used** (skipped)

Following requirement not met: get distribution on NTB2 machine

:white_check_mark: **router: root login without password only** (passed)

:white_check_mark: **router: firewall blocks almost everything** (passed)

:x: **router: web server listening/forwarded on 80** (failed)

```
-- Unable to run curl http://192.168.122.4:80/ --
stdout   :
stderr   : curl: (7) Failed to connect to 192.168.122.4 port 80 after 0 ms: Could not connect to server
--
```

:x: **router: web server listening/forwarded on 443** (failed)

```
-- Unable to run curl https://192.168.122.4:443/ --
stdout   :
stderr   : curl: (7) Failed to connect to 192.168.122.4 port 443 after 0 ms: Could not connect to server
--
```

↷ **router: web server listening/forwarded on 443 with valid certificate** (skipped)

Following requirement not met: web server available on 443 at router

:x: **router: VPN available** (failed)

```
-- Expecting port 1194 to be opened at 192.168.122.4 --
command (1 lines):
  nmap -p 1194 --max-retries 0 --host-timeout 5s -oG - 192.168.122.4
nmap stdout (4 lines):
  # Nmap 7.92 scan initiated Mon Mar  9 03:48:00 2026 as: nmap -Pn -p 1194 --max-retries 0 --host-timeout 5s -oG - 192.168.122.4
  Host: 192.168.122.4 ()	Status: Up
  Host: 192.168.122.4 ()	Ports: 1194/filtered/tcp//openvpn///
  # Nmap done at Mon Mar  9 03:48:00 2026 -- 1 IP address (1 host up) scanned in 0.14 seconds
nmap stderr (0 lines):

--
```

:white_check_mark: **router: local resolver in resolv.conf** (passed)

:white_check_mark: **router: local resolver works** (passed)

↷ **ntb1: local resolver or router in resolv.conf** (skipped)

Following requirement not met: connect to NTB1 as root using teacher key (ROUTER as a jump host)

↷ **ntb1: local resolver works** (skipped)

Following requirement not met: local resolver on ntb1

:white_check_mark: **web: /etc/exports exists and is non-empty** (passed)

:white_check_mark: **web: /etc/exports does not use any no_root_squash** (passed)

:white_check_mark: **web: /etc/exports contains some RW share** (passed)

:x: **web: /etc/exports contains some RO share** (failed)

```
-- No read-only share found on WEB --
/usr/share/nfs *(rw)


--
```

:x: **web: /etc/exports contains RW share with client restriction** (failed)

```
-- No read-write share with client restriction found on WEB --
/usr/share/nfs *(rw)


--
```

:white_check_mark: **e-mail: service listening on port 25 and responds to HELO** (passed)

:white_check_mark: **e-mail: get postfix configuration of mydestination** (passed)

:x: **e-mail: no open relay** (failed)

```
-- swaks succeeded while expecting e-mail to be rejected --
command (1 lines):
  swaks --port 25 --ehlo smoke.test --from attacker@example.com --to victim@example.com --quit-after RCPT
note (1 lines):
  swaks was run on hypervisor with SSH port forward to your ROUTER
rationale (1 lines):
  E-mail not from your domain sent outside your domain should be rejected.
stdout (23 lines):
  === Trying 127.0.0.1:8000...
  === Connected to 127.0.0.1.
  <-  220 web.jiangpe.lan ESMTP Postfix
   -> EHLO smoke.test
  <-  250-web.jiangpe.lan
  <-  250-PIPELINING
  <-  250-SIZE 10240000
  <-  250-VRFY
  <-  250-ETRN
  <-  250-STARTTLS
  <-  250-AUTH PLAIN LOGIN
  <-  250-ENHANCEDSTATUSCODES
  <-  250-8BITMIME
  <-  250-DSN
  <-  250-SMTPUTF8
  <-  250 CHUNKING
   -> MAIL FROM:<attacker@example.com>
  <-  250 2.1.0 Ok
   -> RCPT TO:<victim@example.com>
  <-  250 2.1.5 Ok
   -> QUIT
  <-  221 2.0.0 Bye
  === Connection closed with remote host.
stderr (0 lines):

--
```

:white_check_mark: **e-mail: accepts e-mail to your destination** (passed)

:white_check_mark: **e-mail: accepts e-mail from your destination** (passed)

:x: **e-mail: SMTP available (port 465)** (failed)

```
-- Expecting port 465 to be opened at 10.0.54.20 --
command (1 lines):
  nmap -Pn -p 465 -sV --max-retries 0 --host-timeout 5s -oG - 10.0.54.20
note (1 lines):
  nmap was actually run on hypervisor with SSH port forward to your ROUTER
nmap stdout (4 lines):
  # Nmap 7.92 scan initiated Mon Mar  9 03:48:05 2026 as: nmap -Pn -p 8000 -sV --max-retries 0 --host-timeout 5s -oG - 127.0.0.1
  Host: 127.0.0.1 (localhost)	Status: Up
  Host: 127.0.0.1 (localhost)	Status: Timeout
  # Nmap done at Mon Mar  9 03:48:10 2026 -- 1 IP address (1 host up) scanned in 5.57 seconds
nmap stderr (0 lines):

--
```

:white_check_mark: **e-mail: SMTP available (port 587)** (passed)

:x: **e-mail: POP3 available (port 110)** (failed)

```
-- Expecting port 110 to be opened at 10.0.54.20 --
command (1 lines):
  nmap -Pn -p 110 -sV --max-retries 0 --host-timeout 5s -oG - 10.0.54.20
note (1 lines):
  nmap was actually run on hypervisor with SSH port forward to your ROUTER
nmap stdout (4 lines):
  # Nmap 7.92 scan initiated Mon Mar  9 03:48:12 2026 as: nmap -Pn -p 8000 -sV --max-retries 0 --host-timeout 5s -oG - 127.0.0.1
  Host: 127.0.0.1 (localhost)	Status: Up
  Host: 127.0.0.1 (localhost)	Status: Timeout
  # Nmap done at Mon Mar  9 03:48:17 2026 -- 1 IP address (1 host up) scanned in 5.69 seconds
nmap stderr (0 lines):

--
```

:x: **e-mail: POP3 available (port 995)** (failed)

```
-- Expecting port 995 to be opened at 10.0.54.20 --
command (1 lines):
  nmap -Pn -p 995 -sV --max-retries 0 --host-timeout 5s -oG - 10.0.54.20
note (1 lines):
  nmap was actually run on hypervisor with SSH port forward to your ROUTER
nmap stdout (4 lines):
  # Nmap 7.92 scan initiated Mon Mar  9 03:48:18 2026 as: nmap -Pn -p 8000 -sV --max-retries 0 --host-timeout 5s -oG - 127.0.0.1
  Host: 127.0.0.1 (localhost)	Status: Up
  Host: 127.0.0.1 (localhost)	Status: Timeout
  # Nmap done at Mon Mar  9 03:48:23 2026 -- 1 IP address (1 host up) scanned in 5.68 seconds
nmap stderr (0 lines):

--
```

:white_check_mark: **e-mail: IMAP available (port 143)** (passed)

:x: **e-mail: IMAP available (port 993)** (failed)

```
-- Expecting port 993 to be opened at 10.0.54.20 --
command (1 lines):
  nmap -Pn -p 993 -sV --max-retries 0 --host-timeout 5s -oG - 10.0.54.20
note (1 lines):
  nmap was actually run on hypervisor with SSH port forward to your ROUTER
nmap stdout (4 lines):
  # Nmap 7.92 scan initiated Mon Mar  9 03:48:25 2026 as: nmap -Pn -p 8000 -sV --max-retries 0 --host-timeout 5s -oG - 127.0.0.1
  Host: 127.0.0.1 (localhost)	Status: Up
  Host: 127.0.0.1 (localhost)	Status: Timeout
  # Nmap done at Mon Mar  9 03:48:30 2026 -- 1 IP address (1 host up) scanned in 5.69 seconds
nmap stderr (0 lines):

--
```