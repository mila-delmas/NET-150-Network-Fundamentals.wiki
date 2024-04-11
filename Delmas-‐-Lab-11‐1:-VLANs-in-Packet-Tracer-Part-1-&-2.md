In this lab our goals were:
* Demonstrate  need and impact of  VLANs on networks
* Recognize the distinction between logical and physical switching
* Determine the difference between Trunk and Access ports
* Configure a switch to support multiple VLANs
* Configure switch access ports
* Configure switch trunk ports

Creating VLANs on a Switch:
* Go into the configuration on the switch. 
* Go to the VLAN database.
* Add the name and number of the VLAN you want to create.

Configuring an Interface as an Access Port:
* On each switch, assign a FastEthernet port access to a given VLAN
* That FastEthernet should be wired to the corresponding PC that is on the same VLAN.
* Be sure to make sure you know which PCs will be on the same Network and VLAN otherwise you will not be able to ping.

Configuring an Interface as a Trunk Port:
* When configuring the switch or routers, there is one cable and the device will need to know about multiple VLANs.
* On a switch, configure the gigabit ethernet to be a trunk port with all of the VLANs selected. May need multiple gigabit ethernet cables so be sure to do so for each gigabit cable needed.