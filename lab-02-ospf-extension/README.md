ISP Router Cisco Configuration

Router>hostname ISP #Set router as an Internet Services Provider
ISP>en
ISP#conf t
ISP(config)#int g0/1
ISP(config-if)ip address 198.51.100.2 255.255.255.0
ISP(config-if)#no shutdown
ISP(config-if)#int l0 #Configure loopback interface
ISP(config-if)#ip address 203.0.113.1 #Manually configure the loopback address of ISP
ISP(config-if)#ip route 192.168.1.0 255.255.255.0 198.51.100.1
ISP(config-if)#ip route 192.168.2.0 255.255.255.0 198.51.100.1
