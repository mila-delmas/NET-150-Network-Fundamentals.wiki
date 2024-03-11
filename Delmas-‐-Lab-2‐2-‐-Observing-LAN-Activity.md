Brief Summary
* In this lab, we were tasked to ping the default gateway in the ethernet port in my workstation and captured the packets using wireshark to see what MAC addresses were used.

Command(s) Used
* ipconfig - shows all ip configs
* getmac - gets mac address
* ping - sends packets to say location

Questions
What is the MAC address of your workstation's NIC? What is the MAC address of the Default Gateway Router interface (NIC)?
* The MAC address of my VM is: 00-50-56-99-F2-92
* The address of the default gateway router interface is: 172.16.0.250

What is a MAC address and what are its components?
* A MAC address is a 12-digit hexadecimal number in/on every device connected to a network.
* The block ID (first six digits) and the device ID (the rest of the characters) are the 2 components of a MAC address.

How to get a MAC address.
* Using getmac and ipconfig/all in command prompt.

What is Wireshark and how to use it.
* Wireshark is a software packet analyzer that is used by initializing protocols through built-in features that capture the packets being broadcasted on a network.

How to find a protocol in Wireshark.
* You can find a protocol in wireshark by using the search bar at the top of the window and typing in the protocol.