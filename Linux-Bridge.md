Introduction to Linux Bridge
===
Index
---
[Initialization of the module](#initialization-of-the-module)  
[Initialization of the module1](#initialization-of-the-module1)  
[Initialization of the module2](#Initialization of the module2)  
[LINK1](#LINK1)  
[LINK2](#LINK2)  
[LINK1-U](#LINK1-U)  
[LINK2-U](#LINK2-U)  

Preface
---
This page was written based on **Linux Kernel 4.0-rc2**.  
It could be updated based on **4.0-rcX** in future, but should be noted if it did.

Source Code
---
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  

```
net/bridge/
$ ls
Kconfig      br_fdb.c      br_ioctl.c      br_netlink.c      br_stp.c        br_sysfs_br.c
Makefile     br_forward.c  br_mdb.c        br_nf_core.c      br_stp_bpdu.c   br_sysfs_if.c
br.c         br_if.c       br_multicast.c  br_private.h      br_stp_if.c     br_vlan.c
br_device.c  br_input.c    br_netfilter.c  br_private_stp.h  br_stp_timer.c  netfilter
```

Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  











#Initialization of the module1

aaa


## Initialization of the module2

aaa

# LINK1

## LINK2

LINK1-U
===

LINK2-U
---

aaa

Initialization of the module
===

Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  

Most of the Source code of Linux Bridge is located under net/bridge/.  
You can assume files with no path info on this page are located here.  
