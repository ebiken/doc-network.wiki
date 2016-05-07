# Table of Contents:

* [blogs and web pages](#blogs-and-web-pages)
* [books](#books)
* [video](#video)
* [email threads](#email-threads)

# blogs and web pages

# books

# video
* [SmartNIC: FPGA Innovation in OCS Servers for Microsoft Azure (LL20D - Server)]
(https://www.youtube.com/watch?v=zBpO6g9A3jI)
    * Open Compute Project, US Summit 2016, Streamed live on Mar 10, 2016
    * "Smart NIC" FPGA + NIC-ASIC based NIC used to accelerate Azure hosts servers.
    * Flow policies were handled without problem with 1/10Gbps load.
    * But need HW acceleration for 40~100Gbps. (Too much CPU load)
    * ASIC can't keep up speed (~18 month to role out) so FPGA is the best to use.
    * Also, features are implemented on Software today, which means it MUST be able to change.
    * NIC ASIC is still doing basic offloads. (TCP Segmentation Offload, VLAN/VxLAN encap etc.?)
    * FPGA is applying policy on top of it.

# email threads
* [ovs-dev: ovn: QOS updates with DSCP support](http://openvswitch.org/pipermail/dev/2016-May/070599.html)
    * Discussion about QoS on OVN.
