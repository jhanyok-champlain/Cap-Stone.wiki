This page will host the documentation for the first sprint. 

* [[ GNS3 Documentation ]]

### Main Documentation
We are going to generate a consistent Netflow from each router. Making note of the timestamp the Netflow is generated from. 

* Both of the initial tests will have Kibana up on google chrome. 
* We will begin and end the test by pinging 8.8.8.8 so that we have a reference for when the test starts and stops. 
* Additionally we will record the video, this should not generate Netflow. 
* The video is 5 minutes in length but we will try to make each as close to 6 minutes exactly as possible. 
* The only machines running during the test are the elk-server (collecting netflow), and a Kibaana server. 
* The test will be run on Jon's Desktop computer which will be restart before the test begins so that there  is no chance of background processes running. 
## Netflow Test 1
For the first test we am going to watch a music video for mgmt little dark age on youtube through google chrome. 
| Router | Timestamp | Video |
| ------- | ------ | ----- |
| Edge Router (VyOS) | 17:20-17:26 EST 2/20/21 |[Edge Router Test](https://drive.google.com/file/d/1UcueA2wCV5rPV95m1ag66JCEKeSHfqgM/view?usp=sharing) |


### VyOs - Edge Router
This configuration is pretty standard we used dhcp for our system and followed the network map laid out in previous documents. This was the router we were originally using before switching to a hardware based research.

### PfSense - NetGate
This is a new router we are setting up Netflow on. We are installing a package called softflowd under package manager. Link found in resources.  The package is installed and configured, it is generating Netflow as shows below but cannot send data to our ELK server. 

**Command and results showing Netflow generating on PfSense**
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/softflowd.PNG)

**We also tried Netflow generation on the LAN using softflowd through the command line.**
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/master/softflowd-lan.PNG)

### Cisco 
We had to get a console cable and connect the router to a desktop as the laptops we were using were not Windows 10 Pro. We believe this was a requirement to get the console cable to work. We used Putty to connect to the Cisco 1841 router. We configured the router to network traffic among our environment. Then we configured the Cisco router to send data to the ELK Stack. This was not successful but we have resources showing that we generated Netflow on our Cisco router. Resources for this can be found in resources. 

![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/cisco%20netflow%20stats)