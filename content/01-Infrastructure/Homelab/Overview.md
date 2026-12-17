---
title: Homelab Overview
---
# Introduction
Started roughly in 2020 or later, I somehow started getting into the home server meta. I was inspired by a project I had at work, since that was the first time I got my hands on my first [[01-Infrastructure/Linux/index|Linux]] distro: Linux Mint Cinnamon. 

I knew nothing about Linux and CLI but started slowly learning and getting hooked right away. This made me do some research and I got a Raspberry Pi 5, 8GB RAM. I wanted to do Linux, servers and all that. Since then I went down the rabbit hole. 

## Home Server
For some reason I went full everything, even though I did not know much. In retrospect, that was a great investment, especially looking at the prices right now (RIP RAM, SSD and RPIs).

![[rpi_server.png|353]]

Behold the almighty RPI5 with the [Argon One V3 M.2 NVME case with fan](https://argon40.com/en-de/products/argon-one-v3-m-2-nvme-case). Running off an SSD to increase performance and also no worries about SD card wear and tear. Active cooling to avoid thermal throttling and stability. This one serves me until this day. 

## Hardware
The hardware list is quite limited but here you go:
- RPI5, 8GB RAM, with the respective PSU
- Argon One V3 M.2 NVME case with fan
- SSD, currently 2TB, crazy I know
- [ADS-B Indoor Antenna](https://webshop.jetvision.de/produkt/53200/), more on that [[06-Projects/ADS-B-Antenna-RPI/index|here]]
- Ethernet (!)

## Network
So far pretty simple, and I am not looking to complicate it any soon even though I wanted to. I simply have the RPI directly connected to the router at home and that's it. Since I love diagrams, you can find a bit more detail under [[Network-Topology]].

## Storage
Already mentioned my 2TB SSD, switched from my laptop to the RPI for no special reason. Apart from that I started an [[06-Projects/Raspberry-Pi-NAS/index|RPI NAS]]  just recently as of writing. 

## Services
The core of all home servers, I have plenty, my favorites are Home Assistant, Pi-hole and Nextcloud. But check out  [[01-Infrastructure/Homelab/Services/index|Services]] for much more!

## Management and Monitoring
An important topic, which is also covered by [[01-Infrastructure/Homelab/Services/index|Services]], since I have everything in Docker. 

## Security
As of today, 17/12/26 we entered an age where AI helps do a lot of things. What can be used for good can also be used for bad and we can feel these effects. I have no worry in regards to security for my home server, since I do not expose any services on the internet, though I will still update to the latest version and follow the news closely, especially in regards to critical CVEs 

You cannot be 100% secure, if you want to do so, the [Arch Linux Wiki](https://wiki.archlinux.org/title/Security) on security might help you out:

> You can never make a system 100% secure unless you unplug the machine from all networks, turn it off, lock it in a safe, smother it in concrete and never use it.