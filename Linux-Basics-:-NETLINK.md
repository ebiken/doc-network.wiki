Linux Basics : NETLINK

netlink socket
---
netlink_socket can be created using syntax below:  
```C
netlink_socket = socket(AF_NETLINK, socket_type, netlink_family);
```  

netlink_family are defined in (linux/netlink.h) as NETLINK_xxx.
Below are some examples related to networking.
```C
(linux/netlink.h)
#define NETLINK_ROUTE           0       /* Routing/device hook     */
#define NETLINK_SOCK_DIAG       4       /* socket monitoring       */
#define NETLINK_NFLOG           5       /* netfilter/iptables ULOG */
#define NETLINK_XFRM            6       /* ipsec */
#define NETLINK_FIB_LOOKUP      10
#define NETLINK_NETFILTER       12      /* netfilter subsystem */
#define NETLINK_IP6_FW          13
#define NETLINK_GENERIC         16
#define NETLINK_INET_DIAG       NETLINK_SOCK_DIAG
```

netlink message format
---
netlink message consists from 3 blocks.
- **netlink message header** : General netlink header.  
- **IP Service Template** : Format defined per nlmsg_type.  
- **IP Service Specific data in TLVs** : Attributes dependent on IP Services?

### netlink message header.

```C
(linux/netlink.h)
struct nlmsghdr {
        __u32           nlmsg_len;      /* Length of message including header */
        __u16           nlmsg_type;     /* Message content */
        __u16           nlmsg_flags;    /* Additional flags */
        __u32           nlmsg_seq;      /* Sequence number */
        __u32           nlmsg_pid;      /* Sending process port ID */
};
```

#### `nlmsg_type`  
There are 5 standard message types defined.
```C
(linux/netlink.h)
#define NLMSG_NOOP              0x1     /* Nothing.             */
#define NLMSG_ERROR             0x2     /* Error                */
#define NLMSG_DONE              0x3     /* End of a dump        */
#define NLMSG_OVERRUN           0x4     /* Data lost            */

#define NLMSG_MIN_TYPE          0x10    /* < 0x10: reserved control messages */
```
Below are the major ones described in the RFC 3549.
- **NLMSG_NOOP**
- **NLMSG_ERROR**
  Signals an error containing nlmsgerr structure. This can be used as ACK with error = 0.
- **NLMSG_DONE**
  Describes the end of multi-part message.

### IP Service Template
Example of ifinfomsg which is used for nlmsg_type = RTML_NEWLINK, RTML_DELLINK, RTM_GETLINK.
```C
()
struct ifinfomsg {
        unsigned char   ifi_family;
        unsigned char   __ifi_pad;
        unsigned short  ifi_type;               /* ARPHRD_* */
        int             ifi_index;              /* Link index   */
        unsigned        ifi_flags;              /* IFF_* flags  */
        unsigned        ifi_change;             /* IFF_* change mask */
};
```
### IP Service Specific data in TLVs

