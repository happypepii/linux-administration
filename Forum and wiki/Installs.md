| Service    | Software                   | Package repository                           | Alternatives        | Notes                                                                       |
| ---------- | -------------------------- | -------------------------------------------- | ------------------- | --------------------------------------------------------------------------- |
| Web        | nginx 1.26 (1.29 for ACME) | appstream (nginx repo)                       | Apache HTTP         | [1](https://nginx.org/en/linux_packages.html#RHEL)                          |
| DHCP       | Kea DHCP 2.6               | base                                         | Dnsmasq (DHCP part) |                                                                             |
| VPN        | OpenVPN 2.6                | dnf copr enable @OpenVPN/openvpn-release-2.6 | WireGuard           | [1](https://copr.fedorainfracloud.org/coprs/g/OpenVPN/openvpn-release-2.6/) |
| DNS        | Knot DNS 3.4 (Resolver 6†) | epel (dnf copr enable @cznic/knot-resolver)  | BIND, Unbound & NSD | [1](https://copr.fedorainfracloud.org/coprs/g/cznic/knot-resolver/)         |
| File       | NFS 4.x                    | base                                         | Samba               |                                                                             |
| E-mail     | Postfix 3.8 & Dovecot 2.3  | base                                         | Exim, Cyrus IMAP    |                                                                             |
| Monitoring | Monit 5.3x                 | epel                                         |                     |                                                                             |
| Backup     | Snapper 0.11               | centos-hyperscale-experimental               |                     | [1](https://sigs.centos.org/hyperscale/content/repositories/experimental/)  |

† _Version 6.0.17 does not work properly, use version 6.0.16 instead._