## 1. Install LXC to Ubuntu on AWS EC2

```text
/// Create Ubuntu instance on EC2.

/// Update and Install LXC package
$ sudo apt-get update
$ sudo apt-get install lxc

/// Create LXC containers (CTs)
$ sudo -i
# lxc-create -t ubuntu -n lxc1
# lxc-create -t ubuntu -n lxc2
# lxc-create -t ubuntu -n lxc3

/// Start lxc1 (to confirm it works)
# lxc-start -n lxc1 -d
(Add “-f” if error was shown)
# lxc-start -f /var/lib/lxc/lxc1/config -n lxc1 -d

/// Confirm it’s running
# lxc-ls -f
NAME  STATE    IPV4       IPV6  AUTOSTART
-----------------------------------------
lxc1  RUNNING  10.0.3.23  -     NO
lxc2  STOPPED  -          -     NO
lxc3  STOPPED  -          -     NO

/// Stop lxc1
# lxc-stop -n lxc1
```

## 2. Install OVS (OpenVSwitch)
```text
/// Download source code
http://openvswitch.org/download/
$ wget http://openvswitch.org/releases/openvswitch-2.3.1.tar.gz 
$ tar xvf openvswitch-2.3.1.tar.gz

/// Install required packages mentioned in INSTALL
$ sudo apt-get install autoconf
$ sudo apt-get install libtool
$ sudo apt-get install build-essential

/// Backup / Remove existing openvswitch.ko Kernel Module.
$ cd /lib/modules/<kernel-version>/kernel/net/openvswitch/
$ sudo mv openvswitch.ko openvswitch.ko.backup

/// Make and install
$ cd ~/openvswitch-2.3.1/
$ ./boot.sh
$ ./configure --with-linux=/lib/modules/`uname -r`/build
$ make
$ sudo make install
$ sudo make modules_install

/// Confirm module can be loaded
$ sudo modprobe openvswitch
$ sudo lsmod | grep openvswitch
openvswitch            75931  0
vxlan                  37619  1 openvswitch
gre                    13796  1 openvswitch
libcrc32c              12644  1 openvswitch
```

## Why you need to remove existing Kernel Module before "make modules_install" ?
*Note: you may see message "Can't read private key", but this is warning about kernel module (.ko) not signed and not related to module selection logic above.*

When executing "make modules_install", module will be copied (installed) to directory below.
```text
/lib/modules/<kernel-version>/extra/
ex: /lib/modules/3.13.0-48-generic/extra/
```

Now, when you run "modprobe openvswitch", kernel will search module to use with logic below.  
- This will be used if it exists.
```text
/lib/modules/<kernel-version>/kernel/net/openvswitch/openvswitch.ko
```
- If not, extra/openvswitch.ko will be used.
```text
/lib/modules/<kernel-version>/extra/openvswitch.ko
```

Thus, you need to remove existing "kernel/net/openvswitch/openvswitch.ko" to load "extra/openvswitch.ko" which you compiled from source code.

## 3. create / start / init ovsdb
You need to create / start / init OVS Data Base (ovsdb) before using OVS.
```text
/// Create directory if it doesn't exist.  
sudo mkdir -p /usr/local/etc/openvswitch
/// Create ovsdb
$ sudo ovsdb-tool create /usr/local/etc/openvswitch/conf.db vswitchd/vswitch.ovsschema
/// conf.db will be created under /usr/local/etc/openvswitch
$ ls /usr/local/etc/openvswitch
conf.db

/// start ovsdb-server (configuration database)
$ sudo ovsdb-server --remote=punix:/usr/local/var/run/openvswitch/db.sock \
                 --remote=db:Open_vSwitch,Open_vSwitch,manager_options \
                 --private-key=db:Open_vSwitch,SSL,private_key \
                 --certificate=db:Open_vSwitch,SSL,certificate \
                 --bootstrap-ca-cert=db:Open_vSwitch,SSL,ca_cert \
                 --pidfile --detach

/// initialize the database (only the first time)
$ sudo ovs-vsctl --no-wait init
```

## 4. start the main OVS daemon and create bridge
```text
/// start the main Open vSwitch daemon
$ sudo ovs-vswitchd --pidfile --detach

/// Add bridge
$ sudo ovs-vsctl add-br br100
/// Confirm bridge was created
$ sudo ovs-vsctl show
c9d3228e-7b44-4a7d-b891-4873661097c9
    Bridge "br100"
        Port "br100"
            Interface "br100"
                type: internal
ebilab@awslab01:~$ sudo ovs-vsctl list bridge
_uuid               : 95f69aba-528f-434c-9441-04d3ba24868e
controller          : []
datapath_id         : "0000ba9af6954c43"
datapath_type       : ""
external_ids        : {}
fail_mode           : []
flood_vlans         : []
flow_tables         : {}
ipfix               : []
mirrors             : []
name                : "br100"
netflow             : []
other_config        : {}
ports               : [2b469c98-d8ba-4d36-9536-7bfd6c918241]
protocols           : []
sflow               : []
status              : {}
stp_enable          : false
```

## 5. change LXC CT config to join OVS bridge

Create script LXC will run to bring if up/down
```text
(# vi /etc/lxc/ovsup)
#!/bin/bash

BRIDGE="br100"
ovs-vsctl --may-exist add-br $BRIDGE
ifconfig $5 0.0.0.0 up
ovs-vsctl --if-exists del-port $BRIDGE $5
ovs-vsctl --may-exist add-port $BRIDGE $5
```
```text
(# vi /etc/lxc/ovsdown)
#!/bin/bash

BRIDGE="br100"
ifdown $5
ovs-vsctl del-port br1 $5
```

Make two scripts executable.
```text
# chmod +x /etc/lxc/ovs*
```

Change config file of each CTs to use br100 (OVS bridge)
Comment out link parameter which describing bridge to be connected.  
Add script just mentioned above which are executed after up/down.  
Required for all CTs ... lxc2, lxc3.
```text
(# vi /var/lib/lxc/lxc1/config)
#lxc.network.link = lxcbr0
lxc.network.script.up = /etc/lxc/ovsup
lxc.network.script.down = /etc/lxc/ovsdown
```

Change network script of each CTs to assign static IP.
(Assume network of the bridge is 10.100.0.0/24)
Required for all CTs ... lxc2, lxc3.

```text
(# vi /var/lib/lxc/lxc1/rootfs/etc/network/interfaces)
auto eth0
#iface eth0 inet dhcp
iface eth0 inet static
    address 10.100.0.101
    netmask 255.255.255.0
    gateway 10.100.0.1
    dns-nameservers 8.8.8.8
```

### start CTs in background
You need to shutdown to exit from CT if start in foreground without -d.
```text
# sudo lxc-start -n lxc1 -d
# sudo lxc-start -n lxc2 -d
# sudo lxc-start -n lxc3 -d
```

### Output log after 3 CTs are connected to OVS bridge.
From host node.
```text
root@awslab02:/var/lib/lxc# lxc-ls -f
NAME  STATE    IPV4          IPV6  AUTOSTART
--------------------------------------------
lxc1  RUNNING  10.100.0.101  -     NO
lxc2  RUNNING  10.100.0.102  -     NO
lxc3  RUNNING  10.100.0.103  -     NO

root@awslab02:/var/lib/lxc# ovs-vsctl show
09f7043c-2ec0-40a4-ac89-ace154c503e6
    Bridge "br100"
        Port "vethUS2VVY"
            Interface "vethUS2VVY"
        Port "br100"
            Interface "br100"
                type: internal
        Port "veth8NNHVI"
            Interface "veth8NNHVI"
        Port "veth5QLKS1"
            Interface "veth5QLKS1"
        Port "veth6LB8FN"
            Interface "veth6LB8FN"

root@awslab02:/var/lib/lxc# ovs-vsctl list bridge
_uuid               : 27065092-b701-4ea4-a412-0630a57207f3
controller          : []
datapath_id         : []
datapath_type       : ""
external_ids        : {}
fail_mode           : []
flood_vlans         : []
flow_tables         : {}
ipfix               : []
mirrors             : []
name                : "br100"
netflow             : []
other_config        : {}
ports               : [5a4f0e18-a5ab-4319-a6b1-50bef89e33c8, 73847c61-6e93-48d6-b3f9-e662458aeec8, aab0cd9c-9c09-4959-a7dd-5a65530d38c3, bf58d38b-db70-48f2-9e6e-c4466d7cdb8b, d13038db-0e6d-458e-9f07-2536dc927403]
protocols           : []
sflow               : []
status              : {}
stp_enable          : false

root@awslab02:/var/lib/lxc# ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 9001 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 06:d3:2c:f5:f8:b9 brd ff:ff:ff:ff:ff:ff
    inet 172.30.0.96/24 brd 172.30.0.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::4d3:2cff:fef5:f8b9/64 scope link
       valid_lft forever preferred_lft forever
3: lxcbr0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN group default
    link/ether 7e:e2:cd:c9:bd:9f brd ff:ff:ff:ff:ff:ff
    inet 10.0.3.1/24 brd 10.0.3.255 scope global lxcbr0
       valid_lft forever preferred_lft forever
    inet6 fe80::7ce2:cdff:fec9:bd9f/64 scope link
       valid_lft forever preferred_lft forever
9: veth8NNHVI: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether fe:bf:c7:c7:7e:40 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::fcbf:c7ff:fec7:7e40/64 scope link
       valid_lft forever preferred_lft forever
11: vethUS2VVY: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether fe:5d:ea:05:91:d3 brd ff:ff:ff:ff:ff:ff
    inet6 fe80::fc5d:eaff:fe05:91d3/64 scope link
       valid_lft forever preferred_lft forever
13: veth6LB8FN: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether fe:32:bf:4d:c6:5f brd ff:ff:ff:ff:ff:ff
    inet6 fe80::fc32:bfff:fe4d:c65f/64 scope link
       valid_lft forever preferred_lft forever
```

From CT.
```text
/// attach console (ctrl-a + q to detach)
# lxc-console -n lxc1
(default user/pass = ubuntu/ubuntu)
ubuntu@lxc1:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host
       valid_lft forever preferred_lft forever
8: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast state UP group default qlen 1000
    link/ether 00:16:3e:5c:ec:49 brd ff:ff:ff:ff:ff:ff
    inet 10.100.0.101/24 brd 10.100.0.255 scope global eth0
       valid_lft forever preferred_lft forever
    inet6 fe80::216:3eff:fe5c:ec49/64 scope link
       valid_lft forever preferred_lft forever

ubuntu@lxc1:~$ ping 10.100.0.102 -c 2
PING 10.100.0.102 (10.100.0.102) 56(84) bytes of data.
64 bytes from 10.100.0.102: icmp_seq=1 ttl=64 time=0.215 ms
64 bytes from 10.100.0.102: icmp_seq=2 ttl=64 time=0.054 ms

--- 10.100.0.102 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 999ms
rtt min/avg/max/mdev = 0.054/0.134/0.215/0.081 ms
ubuntu@lxc1:~$ ping 10.100.0.103 -c 2
PING 10.100.0.103 (10.100.0.103) 56(84) bytes of data.
64 bytes from 10.100.0.103: icmp_seq=1 ttl=64 time=0.229 ms
64 bytes from 10.100.0.103: icmp_seq=2 ttl=64 time=0.056 ms

--- 10.100.0.103 ping statistics ---
2 packets transmitted, 2 received, 0% packet loss, time 999ms
rtt min/avg/max/mdev = 0.056/0.142/0.229/0.087 ms

ubuntu@lxc1:~$ arp -an
? (10.100.0.103) at 00:16:3e:48:ca:5f [ether] on eth0
? (10.100.0.102) at 00:16:3e:d3:74:8c [ether] on eth0
? (10.100.0.1) at <incomplete> on eth0
```

## 6. start OVS automatically after reboot.
http://trema.hatenablog.jp/entry/2013/09/15/135628


### Building Open vSwitch Debian packages

Below steps are picked up from ```INSTALL.Debian``` included in OVS tar archive.
Read the original file for latest and full description how to create / install Debian package.

Install the "build-essential" and "fakeroot" packages.
```text
$ sudo apt-get install build-essential fakeroot
```

Obtain and unpack an Open vSwitch source distribution and "cd" into its top level directory.
```text
(under ~/openvswitch-2.3.1)

$ dpkg-checkbuilddeps
dpkg-checkbuilddeps: Unmet build dependencies: debhelper (>= 8) libssl-dev graphviz python-all (>= 2.6.6-3~) python-qt4 python-twisted-conch

$ sudo apt-get install  debhelper libssl-dev graphviz python-all python-qt4 python-twisted-conch
... snip ...

$ dpkg-checkbuilddeps
(no output == all dependencies installed)
```

Run below to build and run unit tests
```text
(if not make-ing for first time)
$ make clean
$ make distclean

$ fakeroot debian/rules binary

(packages are created in the paraent directory of the OVS source destribution)
$ ls ..
openvswitch-2.3.1                            openvswitch-pki_2.3.1-1_all.deb
openvswitch-2.3.1.tar.gz                     openvswitch-switch_2.3.1-1_amd64.deb
openvswitch-common_2.3.1-1_amd64.deb         openvswitch-test_2.3.1-1_all.deb
openvswitch-datapath-dkms_2.3.1-1_all.deb    openvswitch-vtep_2.3.1-1_amd64.deb
openvswitch-datapath-source_2.3.1-1_all.deb  python-openvswitch_2.3.1-1_all.deb
openvswitch-dbg_2.3.1-1_amd64.deb            start-ovs.sh
openvswitch-ipsec_2.3.1-1_amd64.deb
```

### Installing .deb Packages

(debian/openvswitch-switch.README.Debian)

Install kernel module, the "openvswitch-datapath-dkms".
```text
$ sudo dpkg -i openvswitch-datapath-dkms_2.3.1-1_all.deb
```

If dkms something was missing, install first.
```text
dpkg: dependency problems prevent configuration of openvswitch-datapath-dkms:
 openvswitch-datapath-dkms depends on dkms (>= 1.95); however:
  Package dkms is not installed.

$ sudo apt-get install dkms
$ sudo dpkg -i openvswitch-datapath-dkms_2.3.1-1_all.deb
```

Install userspace components of the switch, ```openvswitch-switch``` and ```openvswitch-common```.
```text
$ sudo dpkg -i openvswitch-switch_2.3.1-1_amd64.deb openvswitch-common_2.3.1-1_amd64.deb
```

Reboot and confirm service is running.
```text
$ sudo reboot

$ service openvswitch-switch status
ovsdb-server is running with pid 904
ovs-vswitchd is running with pid 909

!!!!!?????

```
