**Btrfs kernel module install (not signed)**

```
dnf install centos-release-kmods 
dnf install btrfs-progs
```

**Grub default kernel with Grubby**

```
grubby --default-kernel 
grubby --info=ALL 
grubby --set-default-index=X
```

**Disable SecureBoot validation in shim**

```
mokutil --sb-state
mokutil --disable-validation
```