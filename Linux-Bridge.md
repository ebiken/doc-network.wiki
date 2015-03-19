Index
===
[Introduction to Linux Bridge](#introduction-to-linux-bridge)
* [Preface](#preface)
* [Source Code Location](#source-code-location)

[Initialization of the module](#initialization-of-the-module)  
* [item1](#item1)

Introduction to Linux Bridge
===

Preface
---
This page was written based on **Linux Kernel 4.0-rc2**.  
It could be updated based on **4.0-rcX** in future, but should be noted if it did.

Source Code Location
---
Most of the Source code of Linux Bridge is located under `net/bridge/`.  
You can assume files with no path info on this page are located here.  

```C
net/bridge/
$ ls
Kconfig      br_forward.c  br_multicast.c  br_private_stp.h  br_sysfs_br.c
Makefile     br_if.c       br_netfilter.c  br_stp.c          br_sysfs_if.c
br.c         br_input.c    br_netlink.c    br_stp_bpdu.c     br_vlan.c
br_device.c  br_ioctl.c    br_nf_core.c    br_stp_if.c       netfilter
br_fdb.c     br_mdb.c      br_private.h    br_stp_timer.c
```

Initialization of the module
===
Initialization method of Linux Bridge module is registered by are using `module_init()` in `br.c`. 
This is called when module is loaded via `insmod` or `modprobe`.
You can also find method called during `rmmod` registered using `module_exit()`.
```C
module_init(br_init)
module_exit(br_deinit)
```

To understand how the module is initialized, let's look into `br_init` in the same file, `br.c`.  

Summary of Bridge initialization sequence
---
1. `stp_proto_register(&br_stp_proto)`  
aaaaaa  
bbb
1. `br_fdb_init()`  
1. `register_pernet_subsys(&br_net_ops)`  
1. `br_nf_core_init()`  
1. `register_netdevice_notifier(&br_device_notifier)`  
1. `register_netdev_switch_notifier(&br_netdev_switch_notifier)`  
1. `br_netlink_init()`  
1. `brioctl_set(br_ioctl_deviceless_stub)`  


