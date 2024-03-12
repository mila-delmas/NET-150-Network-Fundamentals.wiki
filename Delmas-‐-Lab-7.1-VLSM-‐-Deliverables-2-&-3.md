**Overview**

In this lab, we were tasked with subnetting a class B network to connect two different business sections using the 172.16 private network. Since we had our table with the Network Address, Default Gateway, First Usable, Last Usable, Broadcast Address, and Subnet Mask, it was relatively simple to set everything up in Packet Tracer once you had your layout and cables set up.

**Difficulties Faced**

The difficulties I faced in this lab included the math needed to subnet each network, I had to redo deliverable 1 a few times after realizing my mistakes which were not including the numbers but instead having the CIDR match the number of hosts needed and mistypes I had in my last correction. 

While inputting the default gateway after the IP address I realized that I had used the DG as the IP address so I had to go back and change the last octet by 1 since the default gateway was the first usable IP address. 

I also had to rip both routers to successfully connect North America to Mumbai. 

When I was trying to connect my 3 switches to the router, there were only 2 ports available for Gigabit connection when 3 were needed. So I shut off the router and added a GLC-T module to the upper left corner of the device, turned it back on, and added another port.

**Things to note about the lab are:**

take your time when inputting the addresses and also double-check that you have turned connections on

make a separate "network" for any serial connection that happens between routers

make sure to pay attention to the CIDR number to know how to subnet each IP
