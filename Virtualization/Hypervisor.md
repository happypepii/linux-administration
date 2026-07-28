[Read this](https://www.redhat.com/en/topics/virtualization/what-is-a-hypervisor)
**KVM** acts as a Type-1 (bare-metal) hypervisor by turning the Linux kernel into a hypervisor module. Because KVM lacks interface capabilities, **QEMU** acts as a Type-2 (hosted) virtual machine monitor that emulates hardware (like network cards and disks) and manages the VMs.

[Important video](https://www.youtube.com/watch?v=vXkzVnRJMLI)
[explain KVM vs. QEMU](https://northflank.com/blog/kvm-vs-qemu)
