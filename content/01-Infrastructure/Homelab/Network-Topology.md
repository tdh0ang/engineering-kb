---
title: Network Topology
---
## Overview
The network is super simple, I pretty much have my router, the home/VPN server directly connected to it and the rest are consumer device connected via 2 different switches.

## Network Diagram
![[network_diagram.png]]

## Router
I have to dedicate a section for the router, as I am very dissatisfied with my current router. It is a **Speedport Smart 3** as opposed to my old **Fritz!Box**. Got this from my landlord and it was supplied by Telekom with the contract. It auto-connects and enables Wifi right away which is nice, but in terms of functionality it is quite limited.

Some things I miss from the Fritz!Box:
- **VPN**: While it has VPN it only allows 1 config and one device active at a time. Cherry on top is that you need to find a DynDNS provider in order for it to work long term, otherwise your router IP changes and your config has to be updated again. Fritz!Box did that out of the box
- **DNS**: No chance of changing DNS if its supplied by Telekom. I considered getting another router, but then I'd have double NAT and maybe some more issues so I let it be
- **Interface**: I quite dislike the Speedport interface due to a lot of options being hidden behind expert mode and having to search quite a bit to find out you cannot do things

For now its fine.

## IP Adressing

| Device         | Hostname     | IP Address      |
| -------------- | ------------ | --------------- |
| Router         | speedport.ip | 192.168.178.1   |
| Raspberry Pi 5 | archonlite   | 192.168.178.48  |
| Raspberry Pi 4 | atlas        | 192.168.178.132 |
| Raspberry Pi 3 | aegis        | 192.168.178.131 |
| Thinkcentre    | archon       | 192.168.178.120 |
## Network Configuration
Currently no special configs, except that I had to change the IP subnet, since Speedport gives the router `192.168.2.1` by default and of course all my stuff was hardcoded to `192.168.178.1`. 

Static IP assignment is also important which is done for all servers.

## DNS
As said before, I wish I could change the DNS of my router to my RPI5, since I am running *Pi-hole* and *nginx* with local DNS records for my services `xxx.home`. But yes, the RPI5 acts as a DNS server as well. And right now I am simply pointing each individual device to the RPI manually. 

## Remote Access
You might've seen the RPI3 VPN server in the network diagram. Since I was dissatisfied with the Speedport VPN function, I decided to dust out my RPI3 in order to use it as my VPN server. 

**PiVPN**
It runs [PiVPN](https://www.pivpn.io/) which easily sets it up for you with a few steps following the wizard. 

**DuckDNS**
Another thing required for the VPN to work is [DuckDNS](https://www.duckdns.org/). This is a dynamic DNS provider, needed for VPNs since the routers IP changes over night and your config would need to be updated again. By using a dynamic DNS you point it to your chosen domain and it resolves to your current IP. 

**Port Forwarding**
Me not having anything exposed to the internet was only the half-truth, but either way this is needed for PiVPN/Wireguard in order to work since we have to connect to the VPN server from outside. This is done via the router and should be quite easy to do. 

![[rpi3-vpn.jpg|476]]