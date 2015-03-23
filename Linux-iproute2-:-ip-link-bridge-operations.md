\[ [Previous: Linux iproute2 : ip and ip link overview](https://github.com/ebiken/doc-network/wiki/Linux-iproute2-:-ip-and-ip-link-overview) \]

**Now looking into `ip link` operations related to bridge.**  

Index
---
- [Adding bridge](https://github.com/ebiken/doc-network/wiki/Linux-iproute2-:-Adding-bridge-(ip-link-add))
 : `ip link add name br0 type bridge`
- [Bringing bridge UP](https://github.com/ebiken/doc-network/wiki/Linux-iproute2-:-Bringing-bridge-UP-(ip-link-set))
 : `ip link set dev br0 up`
- [Adding interface to bridge](https://github.com/ebiken/doc-network/wiki/Linux-iproute2-:-Adding-interface-to-bridge-(ip-link-set))
 : `ip link set dev eth1 master br0`
- [Bringing interface UP](https://github.com/ebiken/doc-network/wiki/Linux-iproute2-:-Bringing-interface-UP-(ip-link-set)).
 : `ip link set dev eth1 up`

> Knowledge about netlink is required to understand this section.  
> Check [Linux Basics : NETLINK](https://github.com/ebiken/doc-network/wiki/Linux-Basics-:-NETLINK) for netlink topics related to iproute2 bridge operations.
