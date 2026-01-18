# HomeLab

I've found that having a complex tech environment at home is a key way to accelerate learning. Importantly, having home servers and networking configurations helps expose me to aspects of these systems that would be hard to come by in typical professional environments.

## What is this?

I wanted to have an organized repository for changes and configurations that I make in my homelab.

This repository is designed with dated log entries, as my home setup is ever-evolving.

Click the hyperlink below to be taken to the dated entries, or navigate to ``/Entries``.

### [Entries](/Entries/)

## Current state of my lab environment

### Diagram

![Physical Network](/Entries/2025-12-06_HomeNetwork/PhysicalNetwork.jpg)

![Rack](/Entries/2025-12-06_HomeNetwork/Rack.JPEG)

*Printed bracket is sagging a small amount at the split but I swear it's solid. Cable running through the middle of the rack is the PiKVM PoE, which is intended to be mobile.*

I have a [full depth 14U rack](https://global1resources.com/products/hp-10614-server-rack-enclosure-14u-cabinet) that's housing most of my equipment. I designed this network with a router-on-a-stick style of topology, and maximized compatibility for 2.5Gbps internally. I am currently running:

* OPNsense flashed onto a [Protectli VP2430](https://protectli.com/product/vp2430/), edge router
    * Installed 256GB SSD and 8GB of DDR5
    * Runs DHCP, DNS, NetFlow, WireGuard, plus all the other OPNsense goodies
    * Configured to automatically back up configuration to NAS via SFTP
    * Gateway for all of my VLANs
    * LAG'd with my switch for 5Gbps throughput
    * mDNS repeater for IoT VLAN
    * Designed and printed a 19 inch rack mount

* [TP-Link SG3218XP-M2](https://www.omadanetworks.com/us/business-networking/omada-switch-access-pro/sg3218xp-m2/), managed layer 2 switch
    * 802.1q tags defined and added here
    * LAG'd with edge router for 5Gbps throughput

* [Ubiquiti U7 Pro](https://store.ui.com/us/en/products/u7-pro), access point
    * Broadcasts multiple SSIDs
    * Tags traffic based on SSID before forwarding to switch

* [Synology DS224+](https://www.synology.com/en-us/products/DS224+), file server
    * Partially synced with Google Drive
    * DDNS for WireGuard
    * Most of my devices use this NAS is some fashion for storage
    * 2.5Gbps USB adapter, driver manually installed
    * Designed and printed a 19 inch rack mount

* [Minisforum MS01](https://store.minisforum.com/products/minisforum-ms-01) as a Proxmox host
    * i9-13900HX, 14c20t, installed 1TB SSD and 96GB of DDR5
    * Powerful and reliable host for important VMs and fast iterations
    * Runs Unifi server for AP, seedbox, Docker containers, reverse proxy... 
    * Designed and printed a 19 inch rack mount

* [PiKVM](https://pikvm.org/diy/) for configuring devices
    * Built myself using a Pi 4, PoE HAT, HDMI board, USB C to A cable
    * Very useful for initial device setups, eliminates necessity for a physical monitor and keyboard
    * Designed and printed a case

* [Dell R730](https://i.dell.com/sites/doccontent/shared-content/data-sheets/en/documents/dell-poweredge-r730-spec-sheet.pdf) as a Proxmox host
    * 2x Xeon 2697v4, 36c72t, 128GB DDR4, installed cheap refurb SSDs for boot and storage
    * Replaced CPU heatsinks
    * Tons of CPU and RAM for network simulators, would not trust for anything critical
    * CLI IPMI tools to control fan speed

* [Desktop PC](/Entries/2025-11-01_NewHostAgain/readme.md) as my primary host
    * Composed parts list and built myself
    * Arch Linux (no install script btw)
    * Dual GPU with full dGPU passthrough to a Windows VM configured
