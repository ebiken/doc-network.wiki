Adding bridge
---
Command to add bridge is as follows.   link add name br0 type bridge`  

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
> $ git describe : v3.19.0-42-g36324eb (iproute2)

### Create `struct iplink_req req`:

```C
618 static int iplink_modify(int cmd, unsigned int flags, int argc, char **argv)
619 {
...
628         struct iplink_req req;
631         memset(&req, 0, sizeof(req));
...
633         req.n.nlmsg_len = NLMSG_LENGTH(sizeof(struct ifinfomsg));
634         req.n.nlmsg_flags = NLM_F_REQUEST|flags;
635         req.n.nlmsg_type = cmd;
636         req.i.ifi_family = preferred_family;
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

### Parse command options calling `iplink_parse()`.

```C
638         ret = iplink_parse(argc, argv, &req, &name, &type, &link, &dev, &group, &index);
```
- Values would be set to arguments (ex: &name, &type) as result of this call to be used later.
- Nothing is set to `req.buf` at this moment.
> There are some code in `iplink_parse()` which could set/add flags / attributes to req. However, nothing would be set/add for this case.


### Add interface name "br0" as an attribute of req. `rta_type IFLA_IFNAME`

```C
704                     if (index == -1)
705                             req.i.ifi_index = 0;
... nop ...
710             if (name) {
711                     len = strlen(name) + 1;
... nop ...
716                     addattr_l(&req.n, sizeof(req), IFLA_IFNAME, name, len);
717             }
```
addattr_l() will add attribute with:
- rta_type = IFLA_IFNAME (0x03)
- rta_len  = 8 (len = 4 + attribute header)
- data = br0 (4 bytes: 0x62 0x72 0x30 0x00)
As a result, `req.buf` will be as follows.
```C
(gdb) p/x req.buf
$15 = {0x8, 0x0, 0x3, 0x0, 0x62, 0x72, 0x30, 0x0 <repeats 1017 times>}
```

### Add link type "bridge" as an attribute of req. `rta_type IFLA_INFO_KIND`

First, **container attribute** IFLA_LINKINFO is added.

```C
719             if (type) {
720                     struct rtattr *linkinfo;
721                     char slavebuf[128], *ulinep = strchr(type, '_');
722                     int iflatype;
723
724                     linkinfo = addattr_nest(&req.n, sizeof(req), IFLA_LINKINFO);
```
```C
(gdb) p/x req.buf
$40 = {0x8, 0x0, 0x3, 0x0, 0x62, 0x72, 0x30, 0x0, 0x4, 0x0, 0x12, 0x0 <repeats 1013 times>}
```
You can find `0x4, 0x0, 0x12, 0x0` at tail of `req.buf` where:
- `rta_len = 0x00 0x04 (4 bytes)`  
- `rta_type = 0x00 0x12 (IFLA_LINKINFO)`  

> Note both parameters are unsigned short in little endian order (x86), so bytes are swaped.

Then follows adding IFLA_INFO_KIND attribute to the container.  

```C
725                     addattr_l(&req.n, sizeof(req), IFLA_INFO_KIND, type,
726                              strlen(type));
```
```C
(gdb) p/x req.buf
$55 = {0x8, 0x0, 0x3, 0x0, 0x62, 0x72, 0x30, 0x0, 0x4, 0x0, 0x12, 0x0, 0xa, 0x0, 0x1, 0x0, 0x62, 0x72,
  0x69, 0x64, 0x67, 0x65, 0x0 <repeats 1002 times>}
```
You can find `0x4, 0x0, 0x12, 0x0,` (container) and `0xa, 0x0, 0x1, 0x0, 0x62, 0x72, 0x69, 0x64, 0x67, 0x65, 0x0` (newly added) at tail of `req.buf` where:
- `rta_len  = 0x00 0x04 (4 bytes)`  
- `rta_type = 0x00 0x12 (IFLA_LINKINFO)`  
- `rta_len  = 0x00 0x0a (10 bytes)`
- `rta_type = 0x00 0x01 (IFLA_INFO_KIND)`  
- `data     = 0x62, 0x72, 0x69, 0x64, 0x67, 0x65` (bridge)

Lastly, it will call `addattr_nest_end()` to adjust rta_len of the attribute container.

```C
756                     addattr_nest_end(&req.n, linkinfo);
```
```C
(gdb) p/x req.buf
$66 = {0x8, 0x0, 0x3, 0x0, 0x62, 0x72, 0x30, 0x0, 0x10, 0x0, 0x12, 0x0, 0xa, 0x0, 0x1, 0x0, 0x62,
  0x72, 0x69, 0x64, 0x67, 0x65, 0x0 <repeats 1002 times>}
```
You can find `0x10, 0x0, 0x12, 0x0` in the middle where you can confirm rta_len changed from 4 to 16 (0x10).
- `rta_len  = 0x00 0x10 (16 bytes)` (including padding to adjust to 4 byte alignment)
- `rta_type = 0x00 0x12 (IFLA_LINKINFO)`  

> Note: It would go through below code path but would not be used. (used in if clause and would not step in)

```C
738                             lu = get_link_kind(type);
739                             iflatype = IFLA_INFO_DATA;
(gdb) p lu
$2 = (struct link_util *) 0x667ca0 <bridge_link_util>
```

### Call `rtnl_talk(&rth, &req.n, 0, 0, NULL)` to create a new bridge link.

```C
    763         if (rtnl_talk(&rth, &req.n, 0, 0, NULL) < 0)
    764                 exit(2);
    765
    766         return 0;
    767 }
```

`rtnl_talk()` is part of libnetlink lib and wrapper doing below.
- Create message (iovec, msghdr) and set netlink addr.  
- Set sequence num. Flag NLM_F_ACK to receive ACK.  
- Send netlink message via `sendmsg()`.  
- Receive message via `recvmsg()` and check for error.

**Create message (iovec, msghdr) and set netlink addr.**  
```C
(iproute2/lib/libnetlink.c)
303 int rtnl_talk(struct rtnl_handle *rtnl, struct nlmsghdr *n, pid_t peer,
304               unsigned groups, struct nlmsghdr *answer)
305 {
306         int status;
307         unsigned seq;
308         struct nlmsghdr *h;
309         struct sockaddr_nl nladdr;
310         struct iovec iov = {
311                 .iov_base = (void*) n,
312                 .iov_len = n->nlmsg_len
313         };
314         struct msghdr msg = {
315                 .msg_name = &nladdr,
316                 .msg_namelen = sizeof(nladdr),
317                 .msg_iov = &iov,
318                 .msg_iovlen = 1,
319         };
320         char   buf[16384];
321
322         memset(&nladdr, 0, sizeof(nladdr));
323         nladdr.nl_family = AF_NETLINK;
324         nladdr.nl_pid = peer;
325         nladdr.nl_groups = groups;
```
- peer / groups = 0 from `rtnl_talk()` arguments.

**Set sequence num. Flag NLM_F_ACK to receive ACK.**  
```C
(iproute2/lib/libnetlink.c)
327         n->nlmsg_seq = seq = ++rtnl->seq;
329         if (answer == NULL)
330                 n->nlmsg_flags |= NLM_F_ACK;
```

**Send netlink message via `sendmsg()`.**  
```C
332         status = sendmsg(rtnl->fd, &msg, 0);
```
- Note: `rtnl->fd` is defined in global scope as `&rth` and set via `rtnl_open()` in `main()`.  
(iproute2/ip/ip.c) `struct rtnl_handle rth = { .fd = -1 };`  

**Receive message via `recvmsg()` and check for error.**  
```C
(iproute2/lib/libnetlink.c)
339         memset(buf,0,sizeof(buf));
341         iov.iov_base = buf;

343         while (1) {
344                 iov.iov_len = sizeof(buf);
345                 status = recvmsg(rtnl->fd, &msg, 0);

362                 for (h = (struct nlmsghdr*)buf; status >= sizeof(*h); ) {
363                         int len = h->nlmsg_len;
364                         int l = len - sizeof(*h);

384                         if (h->nlmsg_type == NLMSG_ERROR) {
385                                 struct nlmsgerr *err = (struct nlmsgerr*)NLMSG_DATA(h);
386                                 if (l < sizeof(struct nlmsgerr)) {
 ... nop ...
388                                 } else {
389                                         if (!err->error) {
 ... nop ...
392                                                 return 0;
```
- Since err->error = 0, it will return successfully.