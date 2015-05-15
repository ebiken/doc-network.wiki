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
