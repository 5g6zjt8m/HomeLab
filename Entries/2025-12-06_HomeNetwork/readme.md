# 2025-12-06_HomeNetwork

### What I achieved:
- Designed a new home network topology to take advantage of 2.5Gbps, introduce heavier segmentation and individual control of components
- Fully migrated home clients to a new network

### I did this through:
- Utilizing USB 2.5Gbps adapters for some devices that were not capable of >1Gbps
- Creating several VLANs and firewall rules to better isolate traffic
- Configured a new router, switch, AP, and server

## Old setup

My old network setup lacked sophistication, but was a decent step above using the ISP router/modem. The [RT-AX86U Pro](https://www.asus.com/us/networking-iot-servers/wifi-routers/asus-gaming-routers/rt-ax86u-pro/) offered some nice features but it ultimately was not enough. What specifically bothered me the most was that most simple configuration changes (DHCP reservations, static routes, port forwards, etc) required a complete reboot that'd take a couple minutes to complete. Meaning, every device in the house would lose it's connection to local and external networks.

Every device was connected wirelessly, and those that did not have a wireless card were plugged directly into it. The available ports quickly filled up. The only segmentation was making use of the guest network feature for IoT devices. All other segmentation needed to be done on virtualized routers, like OpenWRT VMs.

### Addressing specific concerns

I wanted to redesign my network to meet the following criteria:

- 2.5Gbps everywhere possible, including WAN
- No 2.5Gbps bottlenecks to WAN
- Better traffic monitoring
- Real firewall controls
- Broadcast multiple SSIDs
- At least 12 physical switchports
- Good hardware for VLAN heavy routing
- mDNS forwarding between VLANs

I explored many options and eventually landed on having different physical devices to serve the necessary purposes. This meant a standalone router, managed layer 2 switch, and access point. A 2.5Gbps managed layer 3 switch is very expensive, and from I recall the options were quite limited. 2.5Gbps is not as well supported as 10Gbps either, and 10Gbps is even more expensive.

### The cutover

I wanted there to be absolute minimal downtime when moving all of the clients on my network to the new infrastructure. I purchased all of the equipment and preconfigured it as far as necessary for a smooth transition, aside from my IoT stuff.

**OPNsense**: Configured basic LAN/WAN connectivity and used Dnsmasq as the DHCP/DNS server. LAG confirmed working with switch. Wireless VLAN configured and confirmed working. Firewall rules set to allow traffic to leave the network via WAN.

**TP-Link Switch**: Prior to cutover, daisy chained to Asus router. Moved over all wired clients to physical switchports. Configured VLANs, confirmed traffic passing through correctly both from the new AP and wired clients. 

**Ubiquiti AP**: Configured test SSIDs to tag traffic prior to forwarding to switch. Confirmed working correctly.

All I needed to do was move the WAN connection from the old Asus router to the new one, reboot the ISP modem so it assigns (or reassigns) a WAN DHCP address to the router, and have the wireless clients connect to a new SSID. Very simple.

## New setup

### Logical topology

I will not be exact as to not expose any potential vulnerabilities. With that in mind, this is the gist of what the logical topology and segmentation looks like:

- Many VLANs separating traffic.

    - Wired
    - Wireless
    - IoT
    - Management
    - Work
    - Servers
    - VPN
    - Will explore MAC VLAN in the future

- Firewall rules allowing/restricting all traffic, specific types of traffic, or host communication between subnets
- LAG between router and switch to ensure no 2.5Gbps bottlenecking under high local load


### Physical topology

*The following section may be redundant with the current version of [Homelab/README.md](/README.md). This topology will inevitably change at some point in the future, so it is permanently documented here.*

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

* [Desktop PC](/Entries/2025-11-01_NewHostAgain/readme.md) 📁 as my primary host
    * Composed parts list and built myself
    * Arch Linux (no install script btw)
    * Dual GPU with full dGPU passthrough to a Windows VM configured


