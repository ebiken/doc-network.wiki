# demoapi setup: SDK3.1 on Ubuntu 14.04.02

This document describes confirmed steps to run "demoapi + ponto-xp on XPliant White Model" on Vanilla Ubuntu 14.04.02.

Most of the issues building XPliant White Model are missing packages. So carefully check logs to find if there are any package missing error logged.

# Table of Contents

* [Overview](#overview)
* [Installation](#installation)
    * [required packages](#required-packages)
    * [File / Directory](#file--directory)
    * [Setup demoapi (Python Flask-restful)](#setup-demoapi-python-flask-restful)
    * [XDK & OVS source code setup](#xdk--ovs-source-code-setup)
    * [Building XPliant White Model via ponto-xp scripts](#building-xpliant-white-model-via-ponto-xp-scripts)
* [Running the DEMO (demoapi + ponto-xp)](#running-the-demo-demoapi--ponto-xp)
    * [Run XPliant simulator (White Model) using ponto-xp](#run-xpliant-simulator-white-model-using-ponto-xp)
    * [Using demoapi to add REST interface](#using-demoapi-to-add-rest-interface)
* [Other misc memo](#other-misc-memo)


# Overview

After following the steps, demoapi, ponto-xp and XPliant White Model would be installed in following directory structure.

* ponto-xp: `$HOME/3.1$ ls ponto-xp/`
* XPliant whilte model: `$HOME/3.1/work/xdk-rel-3-1/`
* demoapi: `$HOME/3.1/demoapi`

Repositories:

* ponto-xp: https://github.com/pontonetworks/ponto-xp
    * Tested on commit c0f7044fc3fc7d75b034386b7a9495a5f00e4bf7
* demoapi: https://github.com/pontonetworks/demoapi
    * Tested on commit a82021db53ce12bd056ab39425d44411c09303f3

# Installation

## required packages

Install following packages.

* Via "apt-get install"
```
> for ponto-xp, XPliant White Model
~$ sudo apt-get update
~$ sudo apt-get upgrade
~$ sudo apt-get install autoconf dh-autoreconf g++ git \
    libpcap-dev libxml2-dev swig libusb-dev lm-sensors libsensors4-dev \
    sharutils python-dev bridge-utils
> for demoapi (REST server)
~$ sudo apt-get install python3-pip
```

* From source code

```
> Install exactly same version (3.8.2) of make.
~$ mkdir tmp
~$ cd tmp
~/tmp$ wget http://ftp.gnu.org/gnu/make/make-3.82.tar.gz
~/tmp$ tar xvf make-3.82.tar.gz
~/tmp$ cd make-3.82/
~/tmp/make-3.82$ ./configure
~/tmp/make-3.82$ make
~/tmp/make-3.82$ sudo make install
```

## File / Directory

Create following directory structure.

* $HOME/3.1/
* $HOME/3.1/work

```
~$ mkdir 3.1
~$ cd 3.1
~/3.1$ mkdir work
```

## Setup demoapi (Python Flask-restful)

* git clone demoapi.

```
$ cd 3.1/
~/3.1$ git clone https://github.com/pontonetworks/demoapi.git
```

* Install required python modules.

```
~/3.1/demoapi$ python --version
Python 2.7.6
~/3.1/demoapi$ python3 --version
Python 3.4.3
~/3.1/demoapi$ sudo pip3 install Flask
~/3.1/demoapi$ sudo pip3 install flask-restful
> moving to connexion module, so will not be required soon
~/3.1/demoapi$ sudo pip3 install connexion
```

* Reboot.
    * May not be required but just to be make sure.
    * `$ sudo reboot`

## XDK & OVS source code setup

* Download and extract SDK source code to `XDK_ROOT=$HOME/3.1/work/xdk-rel-3-1`

```
> download xdk-rel-3-1.general.tar from Cavium support portal.
~/3.1$ tar xvf xdk-rel-3-1.general.tar
README-XDK.md
RELEASE-NOTES-xdk.md
xdk-rel-3-1.general.shar
~/3.1$ ./xdk-rel-3-1.general.shar -d ./work
Extracting XDK to ./work
Making Link ../distro-libs/ubuntu14.04.x86_64/libXp80Wm_64.a in /home/ebiken/3.1/work/xdk-rel-3-1/dist
```

* Download and extract OVS to `OPENVSWITCH_PATH=$HOME/3.1/openvswitch-2.3.0`

``` 
~/3.1$ wget http://openvswitch.org/releases/openvswitch-2.3.0.tar.gz
~/3.1$ tar xvf openvswitch-2.3.0.tar.gz
```

* Download and extract the openvswitch plugin in the XDK root
    * plug-in will be extracted under `$XDK_ROOT/openvswitch/`
```
$ cd ~/3.1/work/xdk-rel-3-1
~/3.1/work/xdk-rel-3-1$ tar xvf ovs-plugin-rel-3.1.tar
ovs-plugin-rel-3.1.tar.gz
README-OVS.md
~/3.1/work/xdk-rel-3-1$ tar xvf ovs-plugin-rel-3.1.tar.gz
```

* Apply Xpliant patches to Open vSwitch sources.
    * Setup environment variables.
    * OPENVSWITCH_PATH -- Absolute path to Open vSwitch source directory
    * XDK_PATH         -- Absolute path to XDK root directory
* Copy paste to apply patches.
    * Can run in any dir using env variables OPENVSWITCH_PATH and XDK_PATH.

```
$ export OPENVSWITCH_PATH=$HOME/3.1/openvswitch-2.3.0/
$ export XDK_ROOT=$HOME/3.1/work/xdk-rel-3-1/

$ cp ${XDK_ROOT}/openvswitch/plugins/xp-ovs-2.3.0.patch ${OPENVSWITCH_PATH} && \
            (cd ${OPENVSWITCH_PATH} && \
            (patch -p0 -i xp-ovs-2.3.0.patch && \
            rm -f xp-ovs-2.3.0.patch && cd -))
$ cp ${XDK_ROOT}/openvswitch/plugins/xp-ovs-maker.patch ${OPENVSWITCH_PATH} && \
            (cd ${OPENVSWITCH_PATH} && \
            (patch -p0 -i xp-ovs-maker.patch && \
            rm -f xp-ovs-maker.patch && cd -))
```

## Building XPliant White Model via ponto-xp scripts

* git clone ponto-xp under $HOME/3.1/

```
~/3.1$ git clone https://github.com/pontonetworks/ponto-xp.git
```

* Confirm XDK_ROOT and OPENVSWITCH_PATH are set matching your environment.
* For XP_OVS_DIST, make sure `$HOME/3.1/ponto-xp/` part is correct. `ovs/xp-ovs-dist` part will be created while running ponto-xp script.

```
~/3.1$ cd ponto-xp/
~/3.1/ponto-xp$ cat xdk-env.sh
# XDK 3.1
XDK_ROOT=$HOME/3.1/work/xdk-rel-3-1
XP_OVS_DIST=$HOME/3.1/ponto-xp/ovs/xp-ovs-dist
OPENVSWITCH_PATH=$HOME/3.1/openvswitch-2.3.0
```

* Confirm namespaces are usable in your environment.
    * simple-netns-test.sh: namespaceが動作するかの簡易テスト
    * brctl-netns-test.sh: Linux Bridgeを使ってnamespace が動作するかの簡易テスト
```
~/3.1/ponto-xp$ sudo ./simple-netns-test.sh
~/3.1/ponto-xp$ sudo ./brctl-netns-test.sh
```

* Build and install XPliant white model.
    * "compile" took 7 min on VirtualBox/Surface Pro 3.
    * remaining two will take less than 10 sec.

```
~/3.1/ponto-xp$ ./gen_xp_ovs.sh compile
~/3.1/ponto-xp$ ./gen_xp_ovs.sh archive
~/3.1/ponto-xp$ ./gen_xp_ovs.sh install
```

# Running the DEMO (demoapi + ponto-xp)

## Run XPliant simulator (White Model) using ponto-xp

Required to run in 3 terminals.

* Terminal:1
    * `~/3.1/ponto-xp$ ./xpSim-run.sh`
    * Ignore `Invalid Read on = XP_ISME_LMKL_SLV_CFG_LM_LDE before mgmt reset is done` for now.
* Terminal:2
    * `~/3.1/ponto-xp$ sudo ./xpOvsSandBox.sh start`
    * Wait a few minutes for WhiteModel initialization completion. 
* Terminal:3
    * Run *after* WhiteModel initialization was completed in Terminal:2.
    * `~/3.1/ponto-xp$ sudo ./netDemo01-run.sh`

After successfully runing all above, below enviroment will be set up.

```
#========================================================
#  Network Topology
#                                             ______________
#                                            |              |
#  host0 -- veth0/vtap0 -- tap_0_0_0_1000 -- +  p0xp0       |
#                                            | xpSim (br0)  |
#  host1 -- veth1/vtap1 -- tap_0_0_1_1000 -- +  p1xp0       |
#                                            |______________|
#
# Hosts:
#     host0: 172.20.0.1/24
#     host1: 172.20.0.2/24
#
# Example:
#     ip netns exec host0 ping 172.20.0.2
#=======================================================
```

Try to ping between host0 / host 1 to confirm environment is setup correctly.

```
[Demo01(0.0.3)]root@ubuntu1404:~/3.1/ponto-xp# ip netns exec host0 ping -c 2 172.20.0.2
PING 172.20.0.2 (172.20.0.2) 56(84) bytes of data.
64 bytes from 172.20.0.2: icmp_seq=1 ttl=64 time=356 ms
64 bytes from 172.20.0.2: icmp_seq=2 ttl=64 time=140 ms

[Demo01(0.0.3)]root@ubuntu1404:~/3.1/ponto-xp# ip netns exec host1 ping -c 2 172.20.0.1
PING 172.20.0.1 (172.20.0.1) 56(84) bytes of data.
64 bytes from 172.20.0.1: icmp_seq=1 ttl=64 time=150 ms
64 bytes from 172.20.0.1: icmp_seq=2 ttl=64 time=125 ms
```

## Using demoapi to add REST interface

* Move to Terminal:2 and run demoapi.
    * It's mandatory to run this in Terminal:2 where XPliant simulator (White Model) is running in sandbox environment.

```
[SandBox(0.2.0)]root@ubuntu1404:~/3.1/ponto-xp# cd ~/3.1/demoapi/
[SandBox(0.2.0)]root@ubuntu1404:~/3.1/demoapi# python3 app-restful.py
```

* Send REST request to the demoapi server (local:8080)
    * could be from any terminal / directory on the server.
```
curl -H "Accept: application/json"  http://localhost:8080/api/dev/version
curl -H "Accept: application/json"  http://localhost:8080/api/dev/ovs/version
> should be { "ovs_version": " xpliant" }
> If you get something like { "ovs_version": " xpliant" },
> most likely you are running demoapi server outside of the sandbox (Terminal:2)    
curl -H "Accept: application/json"  http://localhost:8080/api/dev/ovs/bridge
curl -H "Accept: application/json"  http://localhost:8080/api/dev/ovs/bridge/br0
curl -H "Accept: application/json"  http://localhost:8080/api/dev/ovs/bridge/br0/port
curl -H "Accept: application/json"  http://localhost:8080/api/dev/ovs/bridge/br0/fdb
curl -H "Accept: application/json"  http://localhost:8080/api/dev/xp/bridge/br0/fdb
```

* Example output:

```
~$ curl -H "Accept: application/json"  http://localhost:8080/api/dev/version
{
    "version": "0.2.0a"
}
~$ curl -H "Accept: application/json"  http://localhost:8080/api/dev/ovs/version
{
    "ovs_version": " xpliant"
}
~$ curl -H "Accept: application/json"  http://localhost:8080/api/dev/ovs/bridge
{
    "bridgename": [
        "br0"
    ]
}
~$ curl -H "Accept: application/json"  http://localhost:8080/api/dev/ovs/bridge/br0
{
    "controller": null,
    "datapath-id": "00008ae07934e242",
    "ports": [
        "p0xp0",
        "p1xp0",
        "p3xp0",
        "p2xp0"
    ]
}
~$ curl -H "Accept: application/json"  http://localhost:8080/api/dev/ovs/bridge/br0/port
{
    "ports": [
        "p0xp0",
        "p1xp0",
        "p3xp0",
        "p2xp0"
    ]
}
~$ curl -H "Accept: application/json"  http://localhost:8080/api/dev/ovs/bridge/br0/fdb
{
    "error": {
        "message": "command error"
    }
}
~$ curl -H "Accept: application/json"  http://localhost:8080/api/dev/xp/bridge/br0/fdb
{
    "fdb": [
        {
            "index": "0x1fc51",
            "mac": "9e:ad:e0:60:cd:11",
            "port": "p0xp0",
            "vlan": "100"
        },
        {
            "index": "0x19541",
            "mac": "fa:4b:29:77:7a:66",
            "port": "p1xp0",
            "vlan": "100"
        }
    ]
}
```

# Other misc memo

* Customizing bash prompt.
    * Some times you may want to simplify bash promt for documentation.
    * Type below and it will be simple `$PATH_TO_CURRENT_DIR$ `. (ex: `~$`, `~/3.1$`)
    * `export PS1="\w\\$ "`
    * Check this site to generate customized one: [http://ezprompt.net/](http://ezprompt.net/)

