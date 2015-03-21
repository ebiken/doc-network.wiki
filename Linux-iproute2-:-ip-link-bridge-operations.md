
**Now looking into `ip link` operations related to bridge.**

Index
---
- [Adding bridge](#adding-bridge)  
ip link add name br0 type bridge
- [Bringing bridge UP](#bringing-bridge-up)  
ip link set dev br0 up
- [Adding interface to bridge](#adding-interface-to-bridge)  
ip link set dev eth1 master br0
- [Bringing interface UP](#bringing-interface-up)  
ip link set dev eth1 up
- [](#)  


Adding bridge 
---
ip link add name br0 type bridge // create bridge link br0
a
a
a
a
a


Bringing bridge UP
---
ip link set dev br0 up           // change bridge state to up
a
a
a
a
a

Adding interface to bridge
---
ip link set dev eth1 master br0  // add eht1 to br0
a
a
a
a
a

Bringing interface UP
---
ip link set dev eth1 up          // change eth1 state to up

a
a
a
a
a
