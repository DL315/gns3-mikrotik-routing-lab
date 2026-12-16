# Network-Lab 1
# CCNA-Style Network Lab: GNS3 + MikroTik CHR
A virtual lab built in GNS3 to practise routing fundamentals: IP addressing, static routing, and OSPF.

## Topology
![Topology](images/lab1topology.png)

## Tools
- GNS3 2.2.x with GNS3 VM (VirtualBox, macOS)
- MikroTik RouterOS CHR (x86)
- VPCS end hosts

## What I Built
1. Addressed all router interfaces and hosts
2. Configured static routes between the two LANs
3. Replaced static routes with OSPF (single area)
4. Verified connectivity end to end

## MikroTik to Cisco IOS Equivalent Translations
| MikroTik (What I ran) | Cisco IOS Equivalent | What it does |
| :---: | :---: | :---: |
| /system identity set name=R1 | hostname R1 | Sets the router name |
| /ip address add address=192.168.1.0/24 interface=ether1 | ip address 192.168.1.0 255.255.255.0 | Sets the IP address |
| /ip route add dst-address=192.168.2.0/24 gateway=10.0.0.2 | ip route 192.168.2.0 255.255.255.0 10.0.0.2 | Creates static route |
| /routing ospf instance add name=default version=2 router-id=1.1.1.1 | `router ospf 1` and `router-id 1.1.1.1` | Create OSPF Area 1 and router id 1 |

## Step 1
### R1 configuration
**Set the router name to R1**

`[admin@R1] > /system identity set name=R1` 

Cisco Equivalent =\
`R1>hostname R1`

**Assigned ip address 10.0.0.1 manually to the interface ether1 (On the diagram e0 is ether1)**

`[admin@R1] > /ip address add address=10.0.0.1/30 interface=ether1` 

Cisco Equivalent =\
`R1>enable`\
`R1#configure terminal`\
`R1(config)#int g0/1`\
`R1(config-if)#ip address 10.0.0.1 255.255.255.252`\
`R1(config-if)#no shutdown` *required for Cisco while MikroTik Does not

**Assigned ip address 192.168.1.1 manually to the interface ether2 (On the diagram e1 is ether2)**

`[admin@R1] > /ip address add address=192.168.1.1/24 interface=ether2`

Cisco Equivalent =\
`R1>enable`\
`R1#configure terminal`\
`R1(config)#int g0/2`\
`R1(config-if)#ip address 192.168.1.1 255.255.255.0`\
`R1(config-if)#no shutdown`

### R2 configuration
**Set the router name to R2**

`[admin@R2] > /system identity set name=R2` 

Cisco Equivalent =\
`R2>hostname R2`

**Assigned ip address 10.0.0.2 manually to the interface ether1 (On the diagram e0 is ether1)**

`[admin@R2] > /ip address add address=10.0.0.2/30 interface=ether1`

Cisco Equivalent =\
`R2>enable`\
`R2#configure terminal`\
`R2(config)#int g0/1`\
`R2(config-if)#ip address 10.0.0.2 255.255.255.252`\
`R2(config-if)#no shutdown`

**Assigned ip address 192.168.2.1 manually to the interface ether2 (On the diagram e1 is ether2)**

`[admin@R2] > /ip address add address=192.168.2.1/24 interface=ether2`

Cisco Equivalent =\
`R2>enable`\
`R2#configure terminal`\
`R2(config)#int g0/2`\
`R2(config-if)#ip address 192.168.2.1 255.255.255.0`\
`R2(config-if)#no shutdown`

### Virtual PCs configuration
`PC1> ip 192.168.1.10/24 192.168.1.1`\
`PC1> save`

**Set PC1's ip address (192.168.1.10) with a /24 subnet mask and its default gateway (192.168.1.1), save the configuration to persist after restart**

`PC2> ip 192.168.2.10/24 192.168.2.1`\
`PC2> save`

**Set PC2's ip address (192.168.2.10) with a /24 subnet mask and its default gateway (192.168.2.1), save the configuration to persist after restart**

* Default gateway is important here as PC can only reach its own subnet but not other LAN without it

## Step 2 Static Route
### R1 Configuration
`[admin@R1] > /ip route add dst-address=192.168.2.0/24 gateway=10.0.0.2` 

Cisco Equivalent =\
`R1>enable`\
`R1#configure terminal`\
`R1(config)#ip route 192.168.2.0 255.255.255.0 10.0.0.2`

**Add a static route on R1 to reach the 192.168.2.0/24 subnet (R2's LAN) via the next hop 10.0.0.2 (R2's ether1 address)**

### R2 Configuration
`[admin@R2] > ip route add dst-address=192.168.1.0/24 gateway=10.0.0.1`

Cisco Equivalent =\
`R1>enable`\
`R1#configure terminal`\
`R1(config)#ip route 192.168.1.0 255.255.255.0 10.0.0.1`

**Add a static route on R2 to reach the 192.168.1.0/24 subnet (R1's LAN) via the next hop 10.0.0.1 (R1's ether1 address)**

## Step 3 Dynamic Route (Using OSPF)
### R1 Configuration
`[admin@R1] > /routing ospf instance add name=default version=2 router-id=1.1.1.1`

Cisco Equivalent =\
`R1(config)#router ospf 1`\
`R1(config-router)#router-id 1.1.1.1`

**Get into OSPF configuration mode and set the router OSPF process-ID (locally significant) to 1. Give the OSPF router a unique router-id of 1.1.1.1 for the other OSPF routers to identify this router.**

`[admin@R1] > /routing ospf area add name=backbone area-id=0.0.0.0 instance=default`\
`[admin@R1] > /routing ospf interface-template add area=backbone networks=10.0.0.0/30`

**Enable OSPF on interfaces that falls inside 10.0.0.0/30 range**

Cisco Equivalent =\
`R1(config-router)#network 10.0.0.0 0.0.0.3 area 0`

* network command here takes wildcard mask - inverse of subnet mask
* MikroTik defines the area as a named object, and area-id 0.0.0.0 is what makes it the backbone area (area 0).

**Enable OSPF on interfaces that falls inside 192.168.1.0/24 range. Passive interfaces advertise the network but don't send hellos, which blocks OSPF neighbours from forming within LAN (used for interfaces that go toward end devices, not routers)**

`[admin@R1] > /routing ospf interface-template add area=backbone networks=192.168.1.0/24 passive`

Cisco Equivalent =\
`R1(config-router)#network 192.168.1.0 0.0.0.255 area 0`\
`R1(config-router)#passive-interface g0/2`

*g0/2 is equivalent to e1 on diagram

### R2 Configuration

`[admin@R2] > /routing ospf instance add name=default version=2 router-id=2.2.2.2`\
`[admin@R2] > /routing ospf area add name=backbone area-id=0.0.0.0 instance=default`\
`[admin@R2] > /routing ospf interface-template add area=backbone networks=10.0.0.0/30`\
`[admin@R2] > /routing ospf interface-template add area=backbone networks=192.168.2.0/24 passive`

## Step 4 Verification

**Check for R1 configuration**\
- ether1, ether2 and the loopback (lo) are running; ether3 and ether4 are unused
- Addresses match the plan: 10.0.0.1/30 on ether1 (link to R2), 192.168.1.1/24 on ether2 (LAN)
- DAc routes (distance 0) are the directly connected networks
- DAo route to 192.168.2.0/24 (distance 110) was learned via OSPF from R2 through next hop 10.0.0.2
- OSPF neighbor is R2 (router-id 2.2.2.2) in state Full

![Verification](images/r1output.png)

**Check for R2 configuration**
- ether1, ether2 and the loopback (lo) are running; ether3 and ether4 are unused
- Addresses match the plan: 10.0.0.0/30 on ether1 (link to R1), 192.168.1.1/24 on ether2 (LAN)
- DAc routes (distance 0) are the directly connected networks
- DAo route to 192.168.1.0/24 (distance 110) was learned via OSPF from R1 through next hop 10.0.0.1
- OSPF neighbor is R1 (router-id 1.1.1.1) in state Full

![Verification](images/r2output.png)

**Test ping from PC1 to PC2 to confirm connectivity**

![Verification](images/pc1output.png)

**Test ping from PC2 to PC1 to confirm connectivity**

![Verification](images/pc2output.png)







