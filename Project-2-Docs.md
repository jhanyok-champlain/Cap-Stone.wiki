### Build the SuperMicroServer
Put the ram in, make sure its the right spots (blue ones), installed hard drives and plugged an ethernet cable into the back. Finally turned on the machine. The default ipmi password is found on the motherboard (this took a good 4 hours to find haha).

### Configure ESXi on the SuperMicro Server
We used a usb that had the ESXi iso on it to install on the IPMI server. We had to plug an additional ethernet into the Super micro server so that ESXi had its own address and virtual network to work with. 

### Configure Edge Router
This was pretty easy. the edge router comes pre-configured. We changed the WAN address that ESXi VM Network uses and al devises connected to the router to 192.168.1.0/25 with a default gateway of 192.168.1.1. Also we added a static router for traffic going to the address 192.168.123.0/24 to go to the GNS3 address of 192.168.1.5. This allows the traffic to reach the hypothetical internal network of our GNS3 machine. 

### Create ubuntu boxes to remote into on ESXi

### Connect Server to the internet
this was done automatically by the edge router. The edge router creates an interface and collected a dhcp address from Champlain network. The edge router than gave an internal address to the ESXi server. We configured the network of the ESXi OS through a separate ethernet port on the back of the SuperMicro box. The internal address that any VM connected to the VM network can grab from will be a 192.168.1.0/25 address as dhcp is enabled on that subnet. 

### Create syslog server on ESXi
Creating the server was easy, we gave it an IP address of 192.168.1.10 which was able to gather syslogs from both the edge router and internal fw-gns3 vyos firewall.

### Log internal and external netflow logs to syslog server. 
So we have been working with this both trying to get netflow logs through rsyslogs and using nfdump. Our current path is to create a ubuntu server as nfdump seems to work better on that. This will move our entire logging infrastructure to ubuntu from centos. 

### Install GNS3 VM/ Tranfer our old GNS3 instance (And Configure)
We had to make a new GNS3 VM. this was given the IP address of 192.168.1.5. We also used the address of 192.168.123.0/24 for the internal GNS3 networking. This was the only way we found to route traffic from the internal GNS3 vyos router to the syslog server. 

### Implement Elastic Stack on ESXi
