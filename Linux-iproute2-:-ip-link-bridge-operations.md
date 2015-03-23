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
- Add interface name "br0" as an attribute of req. `rta_type IFLA_IFNAME`
- Add link type "bridge" as an attribute of req. `rta_type IFLA_INFO_KIND`
- Call `rtnl_talk(&rth, &req.n, 0, 0, NULL)` to create a new bridge link.

Let's look into the source code fragments which are doing above.  

> Source code from (iproute2/ip/iplink.c) if not specified.

**Create `struct iplink_req req`:**  
```C
static int iplink_modify(int cmd, unsigned int flags, int argc, char **argv)
{
...
        struct iplink_req req;
        memset(&req, 0, sizeof(req));
...
        req.n.nlmsg_len = NLMSG_LENGTH(sizeof(struct ifinfomsg));
        req.n.nlmsg_flags = NLM_F_REQUEST|flags;
        req.n.nlmsg_type = cmd;
        req.i.ifi_family = preferred_family;
```

Resulting to:
- req.n.nlmsg_flags = NLM_F_REQUEST|NLM_F_CREATE|NLM_F_EXCL
- req.n.nlmsg_type  = RTM_NEWLINK

Note: `struct iplink_req` is a netlink message which consists of 3 blocks.
* nlmsghdr: netlink message header : General netlink header.
* ifinfomsg : IP Service Template : Format defined per nlmsg_type.
* buf[1024] : IP Service Specific data in TLVs (buffer to store Attributes)
```C
struct iplink_req {
        struct nlmsghdr         n;
        struct ifinfomsg        i;
        char                    buf[1024];
};
```

**Parse command options calling `iplink_parse()`.**  
```C
        ret = iplink_parse(argc, argv, &req, &name, &type, &link, &dev, &group, &index);
```
- Values would be set to arguments (ex: &name, &type) as result of this call to be used later.
- Nothing is set to `req.buf` at this moment.
> There are some code in `iplink_parse()` which could set/add flags / attributes to req. However, nothing would be set/add for this case.


**Add interface name "br0" as an attribute of req. `rta_type IFLA_IFNAME`**  
```C
```

**Add link type "bridge" as an attribute of req. `rta_type IFLA_INFO_KIND`**  
```C
```

**Call `rtnl_talk(&rth, &req.n, 0, 0, NULL)` to create a new bridge link.**  
```C
```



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
