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
# start in background (-d)
sudo lxc-start -n lxc1 -d

## 6. start OVS automatically after reboot.