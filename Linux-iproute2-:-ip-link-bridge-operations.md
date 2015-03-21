Index
---
- [](#)
- [](#)
- [](#)
- [](#)

Linux iproute2 : ip link bridge operations

1. ip link add name br0 type bridge // create bridge link br0
1. ip link set dev br0 up           // change bridge state to up
1. ip link set dev eth1 master br0  // add eht1 to br0
1. ip link set dev eth1 up          // change eth1 state to up

