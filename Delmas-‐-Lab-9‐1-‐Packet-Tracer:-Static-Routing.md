Overview

In this lab, our goals were to understand static routing and the limitations of routers for identifying the networks that are not directly connected. We configured simple static routes to allow packets to go over multiple routers to a remote network.

Things to notes

Static Routes are manually entered lists of IP addresses
Use CLI to make static routes ("exit" any existing directories, or "enable" then "configure terminal"), use "ip route "destination" is the network IP, "subnet mask", "next hop" is the router network ip