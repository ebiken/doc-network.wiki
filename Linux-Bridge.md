Index
===
* [Introduction to Linux Bridge](#introduction-to-linux-bridge)
* [Initialization of the module](#initialization-of-the-module)  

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
Method which will initialize Linux Bridge module is registered using `module_init()` in `br.c`. 
This is called when module is loaded via `insmod` or `modprobe`.
You can also find method called during `rmmod` registered using `module_exit()`.
```C
module_init(br_init)
module_exit(br_deinit)
```

To understand how the module is initialized, let's look into `br_init` in the same file, `br.c`.  

Summary of Bridge initialization sequence
---
Methods for initialization are called in below sequence.
```C
static int __init br_init(void)
{
	stp_proto_register(&br_stp_proto);
	br_fdb_init();
	register_pernet_subsys(&br_net_ops);
	br_nf_core_init();
	register_netdevice_notifier(&br_device_notifier);
	register_netdev_switch_notifier(&br_netdev_switch_notifier);
	br_netlink_init();
	brioctl_set(br_ioctl_deviceless_stub);
}
```

1. `stp_proto_register(&br_stp_proto)`    
Register stp_pdu_rcv() to LLC for BPDU processing.  
1. `br_fdb_init()`  
Initialize Forwarding Database (fdb).
1. `register_pernet_subsys(&br_net_ops)`  
Register a network namespace subsystem which has init/exit functions called when network namespaces are created/destroyed respectively.  
1. `br_nf_core_init()`  
Initialize bridge netfilter. (just initializing percpu_counter)
1. `register_netdevice_notifier(&br_device_notifier)`  
Register br_device_event() which will process all netdev notifications. (ex: link up/down)
1. `register_netdev_switch_notifier(&br_netdev_switch_notifier)`  
Register br_netdev_switch_event() which will process notification from *Rocker*, virtual device emulating switch.
1. `br_netlink_init()`  
Initialize netlink.  
1. `brioctl_set(br_ioctl_deviceless_stub)`  
Set IOCTL hook, br_ioctl_deviceless_stub(), which will process IOCTL commands when device does not exists. (TODO: need confirmation)  
Note: br_dev_ioctl() is registered in br_dev_setup() to handle IOCTL commands as bridge device. (br_device.c)  

Now, let's look into details of each functions called above.

1. stp_proto_register(&br_stp_proto)
---
`stp_proto_register()` is defined in (net/802/stp.c) as part of STP (Spanning Tree Protocol) implementation.
This method is used to register function pointer which will process BPDU.
br_stp_rcv(), which is the function to be registered is included in `struct stp_proto br_stp_proto` as below.  

```C
(br.c)
static const struct stp_proto br_stp_proto = {
        .rcv    = br_stp_rcv,
};
```
In `stp_proto_register()`, it will open LLC interface asking to call `stp_pdu_rcv()` for LLC_SAP_BSPAN(0x42), then register `br_stp_proto` including `.rcv = br_stp_rcv` which is called from `stp_pdu_rcv()` to actually handle the BPDU passed from LLC.

```C
(net/802/stp.c)
int stp_proto_register(const struct stp_proto *proto)
{
...
        if (sap_registered++ == 0) {
                sap = llc_sap_open(LLC_SAP_BSPAN, stp_pdu_rcv);
...
                rcu_assign_pointer(stp_proto, proto);
```

2. br_fdb_init()
---
`br_fdb_init()` will initialize FDB by allocating memory area for `br_fdb_cache (global)` which is size of `struct net_bridge_fdb_entry`.

```C
int __init br_fdb_init(void)
{
         br_fdb_cache = kmem_cache_create("bridge_fdb_cache",
                                          sizeof(struct net_bridge_fdb_entry),
                                          0,
                                          SLAB_HWCACHE_ALIGN, NULL);
```

*TODO: How br_fdb_cache is used should be explained in later section.*

3. register_pernet_subsys(&br_net_ops)
---
Register a network namespace subsystem which has init/exit functions called when network namespaces are created/destroyed respectively.
For bridge, it only register `br_net_exit()` which is part of the `br_net_ops`.
```C
static struct pernet_operations br_net_ops = {
        .exit   = br_net_exit,
};
```

4.
---
