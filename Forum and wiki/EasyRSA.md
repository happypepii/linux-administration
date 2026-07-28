```
dnf install epel-release
dnf install easy-rsa
```

```
cd /usr/share/easy-rsa/3
./easyrsa init-pki
./easyrsa build-ca nopass
./easyrsa build-server-full <SERVER_NAME> nopass
./easyrsa build-client-full <CLIENT_NAME> nopass
./easyrsa gen-dh
openvpn --genkey secret ./pki/ta.key
```