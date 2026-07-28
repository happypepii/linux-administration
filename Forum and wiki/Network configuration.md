# Network manual setup[](#network-manual-setup)

```
dmesg | grep eth (avaliable devices)
nmcli connection show (nmcli c) 
nmcli device show (nmcli d)

nmcli connection add type ethernet con-name "<CONNECTION>" ifname "<DEVICE>"
nmcli connection modify <CONNECTION> ipv4.addresses <IP>/<CIDR>
nmcli connection modify <CONNECTION> ipv4.gateway <GATEWAY_IP>
nmcli connection modify <CONNECTION> ipv4.dns <DNS_IP> 

nmcli connection modify <CONNECTION> ipv4.method manual
nmcli connection up <CONNECTION> (if needed) 

ip a (IP check)
ip r (route check)
```

# Firewall settings[](#firewall-settings)

```
firewall-cmd --list-all-zones
firewall-cmd --get-active-zone
firewall-cmd --info-zone <ZONE_NAME>
firewall-cmd --zone=<ZONE_NAME> --add/remove-protocol=<PROTOCOL>
firewall-cmd --zone=<ZONE_NAME> --add/remove-service=<SERVICE> 

nmcli connection modify <DEVICE> connection.zone <ZONE_NAME>
```

Use `--permanent` for persistent settings.

# NAT settings[](#nat-settings)

```
firewall-cmd --permanent --new-policy int-to-ext
firewall-cmd --permanent --policy int-to-ext --add-ingress-zone <ZONE_NAME>
firewall-cmd --permanent --policy int-to-ext --add-egress-zone <ZONE_NAME>
firewall-cmd --permanent --policy int-to-ext --set-target ACCEPT
firewall-cmd --reload

firewall-cmd --get-policies
firewall-cmd --info-policy int-to-ext
```

# PAT settings[](#pat-settings)

`firewall-cmd --zone=<ZONE_NAME> --add-forward-port=port=<PORT_NUMBER>:proto=<TCP/UDP>:toport=<PORT_NUMBER>:toaddr=<IP>`