### `Build the SuperMicro Server`
Put the ram in, make sure its the right spots (blue ones), installed hard drives and plugged an ethernet cable into the back. Finally turned on the machine. The default ipmi password is found on the motherboard (this took a good 4 hours to find haha).

### `Configure ESXi on the SuperMicro Server`
We used a usb that had the ESXi iso on it to install on the IPMI server. We had to plug an additional ethernet into the Super micro server so that ESXi had its own address and virtual network to work with. 

### `Configure Edge Router`
This was pretty easy. The edge router comes pre-configured. We changed the WAN address so that ESXi VM Network and all devices connected to the router have the network address of 192.168.1.0/25 with a default gateway of 192.168.1.1. Also we added a static router for traffic going to the address 192.168.123.0/24 to go to the GNS3 address of 192.168.1.5. This allows the traffic to reach the hypothetical internal network of our GNS3 machine. 

### `Create Ubuntu boxes to remote into on ESXi`
Creating the Ubuntu box for remoting in was a bit more tricky than originally anticipated. Launching and configuring the box was not difficult, but properly setting up Chrome Remote Desktop was very finicky with Ubuntu. The instructions from Google state you can simply install the plugin and program and it will work, but with Ubuntu there are a few extra steps needed to actually enable the box as a CRD host. We found a script on Github which when ran downloads the plugin and application in a way which allows for the setup of Chrome Remote Desktop on the box. The instructions and link to script can be found [here](https://kmyers.me/blog/linux/chrome-remote-desktop-on-ubuntu-20-04-setup-guide-setup-script/). To configure this you need to be signed into a Gmail account. Once set up with a name and a 6+ digit pin, we installed Chrome Remote Desktop on our external remote workstation (Windows 10 Desktop) and logged into the browser with the same Gmail account as before. Google syncs the sessions up and you are able to view the Ubuntu box and login using the pin.

### `Connect Server to the internet`
This was done automatically by the edge router. The edge router creates an interface and collected a dhcp address from Champlain network. The edge router than gave an internal address to the ESXi server. We configured the network of the ESXi OS through a separate ethernet port on the back of the SuperMicro box. The internal address that any VM connected to the VM network will receive is a 192.168.1.0/25 address - as dhcp is enabled on that subnet. 

### `Create syslog server on ESXi`
Creating the server was easy, we gave it an IP address of 192.168.1.10 which was able to gather syslogs from both the edge router and internal fw-gns3 VYOS firewall.

### `Log internal and external netflow logs to syslog server`
This is working using nfdump utility on an Ubuntu server currently called `nf-log`. The server is receiving logs over port 2055. This took us awhile so we may go back and try to set it up on Centos. 

### `Install GNS3 VM/ Tranfer our old GNS3 instance (And Configure)`
We had to make a new GNS3 VM. Our old instance of GNS3 was VMware Workstation GNS3 which led to issues when we tried implementing it to ESXI VMware. This meant we needed to download the GNS3 version purposed for ESXi. Once we did this, the box was given the IP address of 192.168.1.5. We also used the address of 192.168.123.0/24 for the internal GNS3 networking. This was the only way we found to route traffic from the internal GNS3 vyos router to the syslog server. 

### `Implement Elastic Stack on ESXi`
We did not have time to get to this. Will do this over thanksgiving break.

### `References`
https://yurmagccie.wordpress.com/2016/05/18/centos-netflow-collector/ \
https://ixnfo.com/en/installing-nfdump.html \
https://www.noction.com/blog/configuring-netflow-on-vyos-and-huawei-network-devices
https://kmyers.me/blog/linux/chrome-remote-desktop-on-ubuntu-20-04-setup-guide-setup-script/
