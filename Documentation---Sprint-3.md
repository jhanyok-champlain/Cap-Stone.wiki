### This page will host the documentation for Sprint 3.
**Our video recording for our sprint overview, met and unmet objectives, and hands on demonstration can be found [here](https://drive.google.com/file/d/19pJG7kG00LuluCMDKiEDTfX4d3uXPrhF/view?ts=6085c6f3)** \
**All resources / links used in this Sprint can be found [here](https://github.com/jhanyok-champlain/Cap-Stone/wiki/Resources---Sprint-3)**

---
### Task Write Ups
---
### 1) Install and configure Elastalert

We configured Elastalert using the following [resource](https://kifarunix.com/configure-elk-stack-alerting-with-elastalert/). Once we set it up there were some changes we had to make, here is the config file after giving it our specific configuration. 

![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/config.yaml%20elastalert.PNG)

**Outcome** \
This worked and we were able to then begin creating our alert rules


### 2) Craft a search that locates netflow logs indicating a DoS attack

So the DoS attack was very successful. We were able to make an alert that would trigger in the event if more than a normal amount of Netflow packets. Over the past couple of months we found that there were roughly 1000 packets being monitored every 10 minutes. From this we make a search that took into account just that. We also found that even during high traffic times that there were only a few times that packets increased over 2500 in a 10 minute period.  Below is the elastalert alert that we created. 

![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/ddos%20alert%201.PNG)
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/ddos%20alert%202.PNG)
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/ddos%20alert%203.PNG)

We set the search to the index that our Netflow will be ingested too. We also chose to make the control amount of packets in a 10 minute period 1000 and set an alert to trigger if there were more than three times those events. Below is our alert going through the testing and coming back without an alert. 

![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/ddos%20alert%20test%20(normal).PNG)

To test that our alert works functionally we changed the timeframe that the alert would look back to ensure that it would trigger. We set the timeframe to 45 days. So as long as there were more than 3000 events in that time an alert would trigger. This was a successful test as shown below. 

![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/ddos%20test%20alert%20(hit).PNG)

**Outcome** \
This was a successful alert in the next sprint we will test this in production. We now know we are able to use this same method for creating our other alerts.

### 3) Craft a search that locates netflow logs indicating a netcat listener

For this search we are checking for Netflow longs that are on ports that are not traditionally used in our environment. This could be used in production if there are only some ports that are being used. For example a PowerStation may only use a handful of port for production. In this alert we are searching for any netflow taking place on port 6969 which is the port we are using for the netcat connection during the reverse_tcp remote shell attack. 

![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/netstat%20alert%20test.PNG)

**Outcome** \
The outcome of this was an alert which hits when a log comes through with the destination port of 6969. For our environment we created this as a test for the idea, but for an actual environment we would more likely be searching for ports that do NOT equal that known ports which traffic should be traveling on in said environment. 

### 4) Craft a search that locates netflow logs indicating a brute force attempt 

For our ssh search we are looking for more then 6 attempts in a 10 minute period. This should catch an ssh brute force attempt. 

![](https://github.com/jhanyok-champlain/Cap-Stone/blob/master/ssh_alert.PNG)

**Outcome** \
This was a successful outcome where we created an alert that should trigger when the threshold is breached.

### 5) Convert searches into Elastalert rules

**Outcome** \
We took the searches that we used from the attacks and modified them into Elastalert. We were not able to create a search to find a remote code execution. This type of attack is meant to look on the networking level like a normal request and solidifies the fact that not security solution is absolute. 