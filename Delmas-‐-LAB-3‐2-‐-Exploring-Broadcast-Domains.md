Overview

* In this lab exercise, the focus was on observing layer two broadcasts to understand the significance of ARPs (Address Resolution Protocol) and the limitations of layer 2 LANs.

Command Used

No new commands were used just previous knowledge of Wireshark.

Questions

What is ARP?
* ARP, the Address Resolution Protocol, is the method by which a computer locates and associates an IP address with a physical MAC address. The device scans its own ARP cache first using the command "arp -a" command prompt. If the associated MAC address is not found in the cache, the device broadcasts a request onto the network, looking for the MAC address corresponding to the IP.

How to capture a packet and how to look through network traffic?
* To capture a packet using a sniffing tool like Wireshark, you open the application, select where you want to capture network data from, and then click the blue shark fin to start capturing. Once you stop capturing using the red stop block you can then observe the protocols in use, such as TCP, ICMP, and ARP, while browsing the internet or during communication attempts between computers.