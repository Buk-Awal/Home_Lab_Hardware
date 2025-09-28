# Home\_Lab\_Hardware



Core Components

1. Switch
2. Mini PC
3. Uninterrupted Power Supply (UPS)
4. Network Attached Storage (NAS)



**Switches**
At the moment, I have a home router provided by my ISP which does not offer management capabilities and so a managed switch is crucial for my home lab. I am looking for the following capabilities in a switch.



⦁	Management capabilities: This allows you to manage the switch through a command line or an interface. You would have the 	flexibility for VLAN Support, Port Management, Traffic Prioritization (QoS), Redundancy \& Reliability (Spanning Tree 	Protocol - STP/RSTP/MSTP), Link Aggregation (LACP), Monitoring \& Troubleshooting Tools, Security Features and more.



⦁	Low power consumption and noise: The fact that I am setting up the lab at home and not purposely for profit, I need 	power 	efficient equipment so it does suck up my electricity and produce lots of heat.



⦁	10 GbE uplinks on at least 2 ports: Having 10 GbE port(s) would allow higher speeds at least on the uplinks and 	connection 	to storage (NAS) and 1 GbE for work stations.



 	Options to Consider for a Switch



 	MikroTik CRS310-8G+25+IN

 	This switch has 8 ports of 2.5G copper along with two SFP+ 10G uplink. It would work efficiently with newer devices that 	2.5G NICs and would also work with 1 GbE devices. This device is future proof and power efficient.



 	MikroTik CRS305-1G-4S+IN

 	This device has PoE Ethernet port (1G) along with 4 10G SFP+ ports.



 	Netgear GS108T-300NAS

 	This device has 8 managed ports, this could give the opportunity to experiment with VLANs





**Mini PCs**

With power efficiency in mind, Mini Pcs is the go-to for home labs over the standard size desktop or server pc.



**MinisForum MS-A2**

The MinisForum MS-A2 is a standout option as it uniform Ryzen processors and it has Intel NICs which gives you the options to run either VMware or Proxmox. Also, you get DDR5 memory so you can go up to the 128 GB limit now, and multiple NVMe slots. So, this is powerful enough for serious workloads you to run.



**UPS**

This device looks almost negligible but is one of the important component. When choosing UPS, look at the capacity in VA and also pure sine wave output if you want the best and cleanest output for your gear. It should also have a monitoring and control software, using a USB connection or the network.

Here are some brands:

* The APC Back-UPS Pro 1000VA is a dependable choice for small labs. It has enough runtime to gradually shutdown a couple of mini PCs and switch, and it has a nice front display for status at a glance.
* The CyberPower CP1500PFCLCD is a very popular unit in the home lab community. It delivers 1500VA of capacity, pure sine wave output, and USB monitoring. It's a great middle ground for protecting multiple nodes and networking gear



**NAS**

* **Aoostar WTR Max**
* **Ungreen NASync 4800DX**





