### This page will host the documentation for Sprint 1.

---
### Task Write Ups
---
### 1) Get hardware from Foster.

After speaking with Adam and Devin, we decided to use hardware for our NetFlow tests. We grabbed a Cisco 1841 router, NetGate PfSense router, and Juniper Edge router from Foster hall. We took this route because the issues we were running into with GNS3 had been taking our attention away from the initial purpose of our project. Re-gearing with the hardware, we worked together to research how to collect netflow on each router we have borrowed.

---

### 2) Configure Cisco, PfSense, & Juniper Edge router to collect NetFlow logs. Where possible send to Kibana.
##### VyOs - Edge Router
This configuration is pretty standard. We used DHCP for our system and followed the network map laid out in previous documents. This was the router we were originally using before switching to a hardware based research.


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

---
### 4) Decide which pieces of data provided by Netflow are most useful for our project.

---
### 5) Record video about prior GNS3 and where we left it.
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



