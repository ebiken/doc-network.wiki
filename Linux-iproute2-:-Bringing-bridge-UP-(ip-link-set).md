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
