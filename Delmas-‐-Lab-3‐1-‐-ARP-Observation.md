Brief Summary 
* Using Wireshark we were asked to observe ARP (Address Resolution Protocol) operations and conclude about what the packets being sent were when displayed in the results.

Tool(s) Used
Windows:
* arp -d
** clears the arp cache

* ping
** pings an IP on a network

Linux:
* ip -s -s neigh flush all
** will dump the arp cache in linux

* arp -d
** clears arp cache