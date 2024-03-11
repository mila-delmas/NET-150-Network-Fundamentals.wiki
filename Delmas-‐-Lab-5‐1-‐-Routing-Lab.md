Brief Summary 

In this lab, we were tasked with configuring and observing a simple routed network in packet tracer, finding the layer 2 header changes as a packet crosses a router, and understanding the role of a default gateway.

Key Techniques/Troubleshooting Fix

A key technique used in this lab involved setting up a default gateway and routing an IP address on two different networks. To enable communication between devices on the same network, you need to ensure that the default gateway IP matches the router IP. Additionally, devices must share the first 3 ocate of their IP addresses to be part of the same network. For example, 192.168.1.X and 192.168.1.X are on the same network, while 192.168.X.X and 192.169.X.X are not. Subnet masks must also match all devices on the same network (255.255.255.X)

How to connect to a router?

By physically connecting a wire to the router, I established a connection. To ensure communication on the same network, I set the default gateway to match the router's IP address. Use a copper cross-over cable when connecting devices on the same OSI layer (hub-hub, pc-pc, pc-router, pc-printer). Use copper straight-through wires to connect devices operating at different OSI levels (hub-router, switch-pc).