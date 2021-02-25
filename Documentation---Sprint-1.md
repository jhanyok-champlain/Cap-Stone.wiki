### This page will host the documentation for Sprint 1.
**Our video recording for our sprint overview, met and unmet objectives, and hands on demonstration can be found [here](https://drive.google.com/file/d/1lAGfNQD9qLDc2m9BH94Ci4AsyiUfUgsD/view?usp=sharing)** \
**All resources / links used in this Sprint can be found [here](https://github.com/jhanyok-champlain/Cap-Stone/wiki/Resources---Sprint-1)**

---
### Task Write Ups
---
### 1) Get hardware from Foster.

After speaking with Adam and Devin, we decided to use hardware for our NetFlow tests. We grabbed a Cisco 1841 router, NetGate PfSense router, and Juniper Edge router from Foster hall. We took this route because the issues we were running into with GNS3 had been taking our attention away from the initial purpose of our project. Re-gearing with the hardware, we worked together to research how to collect NetFlow on each router we have borrowed. A video about GNS3 and where we left it can be found in #5 of this document. 

---

### 2) Configure Cisco, PfSense, & Juniper Edge router to collect NetFlow logs. Where possible send to Kibana.
##### VyOs - Edge Router
This configuration is pretty standard. We used DHCP for our system and followed the network map laid out [here](https://github.com/jhanyok-champlain/Cap-Stone/blob/master/net%20diagram.PNG). This was the router we have been using since last semester. We have the sampling rate set 1:1 so we pick up all netflow available, and we have it pointing to our netflow collector which then sends the information to filebeat on our ELK stack. The exact configuration of this router can be seen below. \
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/master/vyos%20config)

#### PfSense Netgate SG-1100
This is a new router we are setting up Netflow on. We are installing a package called softflowd under package manager. Link found in resources.  The package is installed and configured, it is generating Netflow as shows below but cannot send data to our ELK server. 

**Command and results showing Netflow generating on PfSense using softflowd on the WAN interface**
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/softflowd.PNG)

**We also generated and collected Netflow logs on the LAN using softflowd through the command line.**
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/master/softflowd-lan.PNG)

#### Cisco 1841 router

We had to get a console cable and connect the router to a desktop as the laptops we were using were not Windows 10 Pro. We believe this was a requirement to get the console cable to work. We used Putty to connect to the Cisco 1841 router over a serial connection. We configured the router so fe0/0 was DHCP and fe0/1 had a static address for our LAN. We also created a DHCP pool on the router so our LAN hosts that were using DHCP (ESXi box) were able to grab an address. With this working, we then configured the Cisco router to collect NetFlow logs. Once this configuration was set, we pointed the NetFlow datagrams to send towards our ELK Stack. Unfortunately, this was not successful and ingestion of these logs was unsuccessful. However, we have resources showing that we generated Netflow on our Cisco router. All resources we used for this can be found [here.](https://github.com/jhanyok-champlain/Cap-Stone/wiki/Resources---Sprint-1). 

Here is a screenshot of the output of our Cisco netflow collection (on the router itself)
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/cisco%20netflow%20stats)

---
### 3) Compare the routers netflow packets.
Much of the netflow we were able to collect on each of the routers we configured was similar. On all three routers, we used Netflow v9. The information we were able to find in each, which is displayed in the screenshots above, our demonstration video, and slideshow, will also be briefly listed below. On all routers, we were able to collect:
| Netflow Data | Description |
| ------- | ------ |
| Source IP | The source IP which the packets were sent from |
| Destination IP | The destination IP which the packets are going to |
| Source Port | The source port on said host which the packets were sent from |
| Destination Port | The destination port which the packets are going to |
| Protocol Number | The [protocol number](https://www.iana.org/assignments/protocol-numbers/protocol-numbers.xhtml) representing the type of packet |
| Bytes in packet | The size of the packet in bytes |

---
### 4) Decide which pieces of data provided by Netflow are most useful for our project.
For our project, we think some of the most important information we will be paying close attention to moving forward are the destination ports, byte size of packets, frequency of transmission, and geolocation.
* Destination ports are important to pay attention to for things like SSH connections or connections to other services we may have running. Many destination ports are not ephemeral, therefor analyzing the port may help us figure out what service something is attempting to connect to.
* Byte size in packets is very important as well. So far in our analysis, we were able to come to the conclusion that certain packets are generally quite similar in size. For example, in our tests we've observed that a TCP packet for an SSH connection will have a size varying between 2.2 and 2.4 KB. Once we begin our malicious tests and want to set up a reverse TCP shell on some port other than 22, searching for packets with a byte size within that range may be one method of detection for that specific attack.
* Frequency of transmission is definitely something we want to keep track of, as any sudden spike or dip will be an anomaly in our logging server. This can come in handy if we complete some sort of DOS attack in later sprints.
* Geolocation is something that has been pretty neat to analyze in the ELK stack. If we want to test some sort of remote connections using a VPN service and make our connection appear as if we are located in China or Russia or somewhere else on the globe, the Geolocation heat map will be a useful tool to point this out. 

---
### 5) Record video about prior GNS3 and where we left it.
GNS3 seems to be a powerful piece of tech. For our use case, we felt it was taking our attention away from the purpose of this Capstone project. We continuously ran into inconsistencies with network connectivity, the exporting of netflow, and the booting of the virtual machines. Part of the issue we were running into was we could not ping any hosts inside the GNS3 box due to either NAT or some other virtual bridge which we were having difficulty understanding, making our overall goal of tracking netflow in both directions and understanding what it may look like normally quite difficult. Below is linked the GNS3 documentation along with a short demonstration video of where we left the tool before we reoriented our focus towards hardware.
[[ GNS3 Documentation ]]

---
### 6) Establish a baseline of Netflow traffic in our ELK stack with Filebeat NetFlow module.

For an initial test of NetFlow collection and sampling, we did a predefined test on Jon's workstation. He recorded a video demonstrating this test and explaining the idea behind it.

| Router | Timestamp | Video |
| ------- | ------ | ----- |
| Edge Router (VyOS) | 17:20-17:26 EST 2/20/21 |[Edge Router Test](https://drive.google.com/file/d/1UcueA2wCV5rPV95m1ag66JCEKeSHfqgM/view?usp=sharing) |

Test Overview
* On the VyOS router we will watch a video for 5 minutes. 
* We will begin and end the test by pinging 8.8.8.8 so that we have a reference for when the test starts and stops. 
* Additionally we will record the video, this should not generate Netflow. 
* The video is 5 minutes in length but we will try to make each as close to 6 minutes exactly as possible. 
* The only machines running during the test are the elk-server (collecting netflow), and a Kibana server. 
* The test will be run on Jon's Desktop computer which will be restart before the test begins so that there  is no chance of background processes running. 

After this test was complete and we continued to collect Netflow within our ELK stack, we realized there would be a LOT more data that our simple test could generate. From then on, we let our baseline naturally form by using our computers as we would normally and letting a large amount of Netflow data be collected. Within the ELK stack filebeat module, there is an abundance of information and statistics that are presented in different dashboards which we can use for analysis. In our slideshow, which you can find [here](https://docs.google.com/presentation/d/1qMVNqrjGzXPFrxYpul674qWu6eKdjS42BbQOdV3KKmU/edit?usp=sharing), we show the tip of the iceburg when it comes to the data we have been able to collect. This includes the baseline of our web traffic (websites, domains, protocols, ips, services, and more) which we will be able to observe the differences in once we begin our different malicious tests against the host or the network as a whole.

---


