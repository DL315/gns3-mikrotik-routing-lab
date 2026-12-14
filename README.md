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

## Step 1
# R1 configuration
`/system identity set name=R1` (Cisco Equivalent = `hostname R1`)
Set the router name to R1

`/ip address add address=10.0.0.1/30 interface=ether1` (Cisco Equivalent = `int g0/1`, `ip address 10.0.0.1 255.255.255.252`, `no shutdown` *required for Cisco while MikroTik Does not)
Assigned ip address 10.0.0.1 manually to the interface ether1 (On the diagram e0 is ether1)

`/ip address add address=192.168.1.1/24 interface=ether2` (Cisco Equivalent = `int g0/2`, `ip address 192.168.1.1 255.255.255.0`, `no shutdown`)
Assigned ip address 192.168.1.1 manually to the interface ether2 (On the diagram e1 is ether2)

| MikroTik (What I ran) | Cisco IOS Equivalent | What it does |
| :--- | :---: | ---: |
| /system identity set name=R1 | hostname R1 | Sets the router name |

# R2 configuration
`/system identity set name=R2` (Cisco Equivalent = `hostname R2`)
Set the router name to R2

`/ip address add address=10.0.0.2/30 interface=ether1` (Cisco Equivalent = `enable`, `configure terminal`, `int g0/1`, `ip address 10.0.0.2 255.255.255.252`, `no shutdown`)
Assigned ip address 10.0.0.2 manually to the interface ether1 (On the diagram e0 is ether1)

`/ip address add address=192.168.2.1/24 interface=ether2` (Cisco Equivalent = `enable`, `configure terminal`, `int g0/2`, `ip address 192.168.2.1 255.255.255.0`, `no shutdown`)
Assigned ip address 192.168.2.1 manually to the interface ether2 (On the diagram e1 is ether2)

# Virtual PCs configuration
`PC1> ip 192.168.1.10/24 192.168.1.1`
`PC1> save`
Set PC1's ip address (192.168.1.10) with a /24 subnet mask and its default gateway (192.168.1.1), save the configuration to persist after restart

`PC2> ip 192.168.2.10/24 192.168.2.1`
`PC2> save`
Set PC2's ip address (192.168.2.10) with a /24 subnet mask and its default gateway (192.168.2.1), save the configuration to persist after restart

* Default gateway is important here as PC can only reach its own subnet but not other LAN without it

## Step 2 Static Route
`[admin@R1] > ip route add dst-address=192.168.2.0/24 gateway=10.0.0.2` 

Cisco Equivalent = 
`R1>enable` 
`R1#configure terminal`
`R1(config)#ip route 192.168.2.0 255.255.255.0 10.0.0.2`

Add a static route on R1 to reach the 192.168.2.0/24 subnet (R2's LAN) via the next hop 10.0.0.2 (R2's ether1 address)

`[admin@R2] > ip route add dst-address=192.168.1.0/24 gateway=10.0.0.1`

Cisco Equivalent = 
`enable`
`configure terminal`
`ip route 192.168.1.0 255.255.255.0 10.0.0.1`

Add a static route on R2 to reach the 192.168.1.0/24 subnet (R1's LAN) via the next hop 10.0.0.1 (R1's ether1 address)

## Step 3 Dynamic Route (Using OSPF)
R1> /routing ospf instance add name=default version=2 router-id=1.1.1.1
Cisco Equivalent = 
`router ospf 1`
`router-id 1.1.1.1`

R1> /routing ospf area add name=backbone area-id=0.0.0.0 instance=default
R1> /routing ospf interface-template add area=backbone networks=10.0.0.0/30
Cisco Equivalent = 
`network 10.0.0.0 0.0.0.3 area 0`
*network command takes wildcard mask - inverse of subnet mask

R1> /routing ospf interface-template add area=backbone networks=192.168.1.0/24 passive
Cisco Equivalent =
`network 192.168.1.0 0.0.0.255 area 0`
`passive-interface g0/2` g0/2 is equivalent to e1 on diagram

R2> /routing ospf instance add name=default version=2 router-id=2.2.2.2
R2> /routing ospf area add name=backbone area-id=0.0.0.0 instance=default
R2> /routing ospf interface-template add area=backbone networks=10.0.0.0/30
R2> /routing ospf interface-template add area=backbone networks=192.168.2.0/24 passive

## Step 4 Verification

/interface print
/ip address print
/ip route print
/routing ospf neighbor print
PC1> ping 192.168.2.10






