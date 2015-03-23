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