# Network-Lab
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
`/system identity set name=R1 (Cisco Equivalent = hostname R1)`
Set the router name to R1

`/ip address add address=10.0.0.1/30 interface=ether1 (Cisco Equivalent = int g0/1, ip address 10.0.0.1 255.255.255.252, no shutdown` *required for Cisco while MikroTik Does not)
Assigned ip address 10.0.0.1 manually to the interface ether1 (On the diagram e0 is ether1)

`/ip address add address=192.168.1.1/24 interface=ether2 (Cisco Equivalent = int g0/2, ip address 192.168.1.1 255.255.255.252, no shutdown)`
Assigned ip address 192.168.1.1 manually to the interface ether2 (On the diagram e1 is ether2)

| MikroTik (What I ran) | Cisco IOS Equivalent | What it does |
| :--- | :---: | ---: |
| /system identity set name=R1 | hostname R1 | Sets the router name |

# R2 configuration
/system identity set name=R2 (Cisco Equivalent = hostname R2)
Set the router name to R2

/ip address add address=10.0.0.2/30 interface=ether1 (Cisco Equivalent = int g0/1, ip address 10.0.0.2 255.255.255.252, no shutdown)
Assigned ip address 10.0.0.2 manually to the interface ether1 (On the diagram e0 is ether1)

/ip address add address=192.168.2.1/24 interface=ether2 (Cisco Equivalent = int g0/2, ip address 192.168.2.1 255.255.255.252, no shutdown)
Assigned ip address 192.168.2.1 manually to the interface ether2 (On the diagram e1 is ether2)

# Virtual PCs configuration
PC1> ip 192.168.1.10/24 192.168.1.1
PC1> save
Assign ip address to PC and assign the next hop address, save the configuration

PC2> ip 192.168.2.10/24 192.168.2.1
PC2> save
Assign ip address to PC and  assign the next hop address, save the configuration

## Step 2 Static Route
R1> ip route add dst-address=192.168.2.0/24 gateway=10.0.0.2
Assign to the router the route to the address 192.168.2.0/24 subnet via the next hop 10.0.0.2

R2> ip route add dst-address=192.168.1.0/24 gateway=10.0.0.1
Assign to the router the route to the address 192.168.1.0/24 subnet via the next hop 10.0.0.1

## Step 3 Dynamic Route (Using OSPF)








