Index
---
* [Initialization of the module](#initialization-of-the-module)
* [Summary of Bridge initialization sequence](#summary-of-bridge-initialization-sequence)
* [Diving into each functions](#diving-into-each-functions)

Initialization of the module
---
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
2. `br_fdb_init()`  
Initialize Forwarding Database (fdb).
3. `register_pernet_subsys(&br_net_ops)`  
Register a network namespace subsystem which has init/exit functions called when network namespaces are created/destroyed respectively.  
4. `br_nf_core_init()`  
Initialize bridge netfilter. (just initializing percpu_counter)
5. `register_netdevice_notifier(&br_device_notifier)`  
Register br_device_event() which will process all netdev notifications. (ex: link up/down)
6. `register_netdev_switch_notifier(&br_netdev_switch_notifier)`  
Register br_netdev_switch_event() which will process notification from *Rocker*, virtual device emulating switch.
7. `br_netlink_init()`  
Initialize netlink.  
8. `brioctl_set(br_ioctl_deviceless_stub)`  
Set IOCTL hook, br_ioctl_deviceless_stub(), which will process IOCTL commands when device does not exists. (TODO: need confirmation)  
Note: br_dev_ioctl() is registered in br_dev_setup() to handle IOCTL commands as bridge device. (br_device.c)  

Diving into each functions
---
Now, let's look into the details of each functions called in `br_init()`.

### 1. stp_proto_register(&br_stp_proto)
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

### 2. br_fdb_init()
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

### 3. register_pernet_subsys(&br_net_ops)
Register a network namespace subsystem which has init/exit functions called when network namespaces are created/destroyed respectively.  
For bridge, it only registers `br_net_exit()` which is part of the `br_net_ops`.
```C
static struct pernet_operations br_net_ops = {
        .exit   = br_net_exit,
};
```

### 4. br_nf_core_init()
`br_nf_core_init()` simply set `pcpuc_entries` in `fake_dst_ops` to 0.  
Note that `pcpuc_entries` is part of `struct dst_ops (include/net/dst_ops.h)`, and there are some other function pointers and variables which are not initialized in fake_dst_ops definition below.

*TODO: Identify why netfilter wants this fake_dst_ops (fake destination cache?) in the first place.*  

```C
(net/bridge/br_nf_core.c)
static struct dst_ops fake_dst_ops = {
        .family         = AF_INET,
        .protocol       = cpu_to_be16(ETH_P_IP),
        .update_pmtu    = fake_update_pmtu,
        .redirect       = fake_redirect,
        .cow_metrics    = fake_cow_metrics,
        .neigh_lookup   = fake_neigh_lookup,
        .mtu            = fake_mtu,
};
```

Simplified view of the code path:
```C
(br_nf_core.c)
int __init br_nf_core_init(void)
        return dst_entries_init(&fake_dst_ops);
        > (include/net/dst_ops.h)
        > static inline int dst_entries_init(struct dst_ops *dst)
                return percpu_counter_init(&dst->pcpuc_entries, 0, GFP_KERNEL);
                > (include/linux/percpu_counter.h)
                > static inline int percpu_counter_init(struct percpu_counter *fbc, s64 amount, gfp_t gfp)
                        fbc->count = amount;
```

### 5. register_netdevice_notifier(&br_device_notifier)
Register `br_device_event()` to Kernel Notifier Chain which will process all netdev notifications. (ex: link up/down)
```C
static struct notifier_block br_device_notifier = {
        .notifier_call = br_device_event
};

static int __init br_init(void)
{
...
        register_netdevice_notifier(&br_device_notifier)
```

In `br_device_event()`, below NETDEV related notifications are processed mainly in `switch (event) { case NETDEV_XXX: }`.
```C
NETDEV_REGISTER
NETDEV_CHANGEMTU
NETDEV_CHANGEADDR
NETDEV_CHANGE
NETDEV_FEAT_CHANGE
NETDEV_DOWN
NETDEV_UP
NETDEV_UNREGISTER
NETDEV_CHANGENAME
NETDEV_PRE_TYPE_CHANGE
NETDEV_RESEND_IGMP
```

### 6. register_netdev_switch_notifier(&br_netdev_switch_notifier)
Register `br_netdev_switch_event()` which will process notification from Rocker, virtual device emulating switch developed by Jiri Pirko and Scott Feldman.  
Only below two events are processed in `br_netdev_switch_event()`
```C
NETDEV_SWITCH_FDB_ADD
NETDEV_SWITCH_FDB_DEL
```
> Rocker currently supports offloading basic Layer 2 switching (bridging) to the device and L3, ACL, OVS/OpenFlow are planned. Thus always check the source code for changes expecting it to happen frequently.  
> Some links to start learning Rocker.
> - https://netdev01.org/docs/feldman-Rocker.pdf
> - http://lists.nongnu.org/archive/html/qemu-devel/2014-12/msg03656.html
> - https://github.com/scottfeldman/qemu-rocker

### 7. br_netlink_init()
3 functions are called for netlink related initialization in `br_netlink_init()`.  
```C
(net/bridge/br_netlink.c)
int __init br_netlink_init(void)
{
...
        br_mdb_init();
        rtnl_af_register(&br_af_ops);
        err = rtnl_link_register(&br_link_ops);
```

**1. `br_mdb_init(void)`**  
3 rtnetlink message types are registered.
```C
(net/bridge/br_mdb.c)
void br_mdb_init(void)
{
        rtnl_register(PF_BRIDGE, RTM_GETMDB, NULL, br_mdb_dump, NULL);
        rtnl_register(PF_BRIDGE, RTM_NEWMDB, br_mdb_add, NULL, NULL);
        rtnl_register(PF_BRIDGE, RTM_DELMDB, br_mdb_del, NULL, NULL);
}

(net/core/rtnetlink.c)
/* rtnl_register proto type: */
void rtnl_register(int protocol, int msgtype,
                   rtnl_doit_func doit, rtnl_dumpit_func dumpit,
                   rtnl_calcit_func calcit)
```

**2. ` rtnl_af_register(&br_af_ops);`**  
Register rtnl_af_ops (address family operations) with rtnetlink.  
`.get_link_af_size` is Function to calculate size of address family specific netlink attributes.
```C
(net/bridge/br_netlink.c)
static struct rtnl_af_ops br_af_ops __read_mostly = {
        .family                 = AF_BRIDGE,
        .get_link_af_size       = br_get_link_af_size,
};
```

**3. `rtnl_link_register(&br_link_ops);`**  
Register rtnl_link_ops with rtnetlink.  
This includes br_dev_setup() which is used to setup a new bridge device.  
```C
(net/bridge/br_netlink.c)
struct rtnl_link_ops br_link_ops __read_mostly = {
        .kind                   = "bridge",
        .priv_size              = sizeof(struct net_bridge),
        .setup                  = br_dev_setup,
        .maxtype                = IFLA_BRPORT_MAX,
        .policy                 = br_policy,
        .validate               = br_validate,
        .newlink                = br_dev_newlink,
        .changelink             = br_changelink,
        .dellink                = br_dev_delete,
        .get_size               = br_get_size,
        .fill_info              = br_fill_info,

        .slave_maxtype          = IFLA_BRPORT_MAX,
        .slave_policy           = br_port_policy,
        .slave_changelink       = br_port_slave_changelink,
        .get_slave_size         = br_port_get_slave_size,
        .fill_slave_info        = br_port_fill_slave_info,
};
```

### 8. brioctl_set(br_ioctl_deviceless_stub)
Set IOCTL hook `br_ioctl_deviceless_stub()` which will process IOCTL commands when device does not exists, SIOCBRADDBR / SIOCBRDELBR, for adding / removing bridge device.  
SIOCGIFBR / SIOCSIFBR are for old interface which calls `old_deviceless(net, uarg)`. Commands in uarg are used for further processing. (BRCTL_ADD_BRIDGE / BRCTL_DEL_BRIDGE / BRCTL_GET_VERSION / BRCTL_GET_BRIDGES)

> Note: `br_dev_ioctl()` is registered in `br_dev_setup()` to handle IOCTL commands as bridge device. (br_device.c)  
> TODO: details should be explained in section about "adding bridge".

```C
(net/bridge/br_ioctl.c)
int br_ioctl_deviceless_stub(struct net *net, unsigned int cmd, void __user *uarg)
{
        switch (cmd) {
        case SIOCGIFBR:
        case SIOCSIFBR:
                return old_deviceless(net, uarg);

        case SIOCBRADDBR:
        case SIOCBRDELBR:
        {
...
                if (cmd == SIOCBRADDBR)
                        return br_add_bridge(net, buf);
                return br_del_bridge(net, buf);
        }
...
```

### EOF