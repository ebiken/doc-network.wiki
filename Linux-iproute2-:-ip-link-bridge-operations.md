\[ [Previous: Linux iproute2 : ip and ip link overview](https://github.com/ebiken/doc-network/wiki/Linux-iproute2-:-ip-and-ip-link-overview) \]

**Now looking into `ip link` operations related to bridge.**  

> Knowledge about netlink is required to understand this page.  
> Check [Linux Basics : NETLINK](https://github.com/ebiken/doc-network/wiki/Linux-Basics-:-NETLINK) for netlink topics related to iproute2 bridge operations.

Index
---
- [Adding bridge](#adding-bridge) : `ip link add name br0 type bridge`
- [Bringing bridge UP](#bringing-bridge-up) : `ip link set dev br0 up`
- [Adding interface to bridge](#adding-interface-to-bridge) : `ip link set dev eth1 master br0`
- [Bringing interface UP](#bringing-interface-up) : `ip link set dev eth1 up`
- [](#)  


Adding bridge
---
Command to add bridge is as follows.  
`ip link add name br0 type bridge`  

When this command is executed, `do_iplink()` will call  
`iplink_modify(RTM_NEWLINK, NLM_F_CREATE|NLM_F_EXCL, argc-1, argv+1);`  
which will do below.

- Create `struct iplink_req req` to store parameters when in rtnetlink message.
- Parse command options calling `iplink_parse()`.
- Add attribute to req: rta_type IFLA_IFNAME, data "br0".  
(rta_type: rtnetlink attribute type)  
- Add attribute to req: rta_type IFLA_INFO_KIND, data "bridge".
- Call rtnl_talk(&rth, &req.n, 0, 0, NULL) to create new bridge link.




** TODO TODO TODO TODO TODO **

Bringing bridge UP
---
Command to bring bridge UP is as follows.  
`ip link set dev br0 up`  
  
When this command is executed,  
`iplink_modify(RTM_NEWLINK, 0, argc-1, argv+1);`  
is called from `do_iplink()`.  

a
a
a
a
a

Adding interface to bridge
---
Command to add bridge is as follows.  
`ip link set dev eth1 master br0`  
  
When this command is executed,  
`iplink_modify(RTM_NEWLINK, 0, argc-1, argv+1);`  
is called from `do_iplink()`.  

a
a
a
a

Bringing interface UP
---
Command to add bridge is as follows.  
`ip link set dev eth1 up`  

  
When this command is executed,  
`iplink_modify(RTM_NEWLINK, 0, argc-1, argv+1);`  
is called from `do_iplink()`.  

a
a
a
a
a
