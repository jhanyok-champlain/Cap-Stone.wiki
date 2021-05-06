### General
For testing our alerts we will do a similar process to sprint three where we take advantage of the built-in testing tools provided by Elastalert. This involves running a python script which will instruct elastalert to search back 10 minutes in our log data for a pattern which matches a given rule. Once we run one of our attacks, we will run the python script and see whether or not this rule detected the activity. The following will be run to capture the past ten minutes of data. 

`elastalert-test-rule --config <path-to-config-file> example_rules`

From this we will get a prompt that shows us if our attacks are being picked up. We will run this test immediately after we get confirmation of the attack taking place. 

This is just testing in a production environment we understand that we would setup these alerts in a manner that would run them automatically on a set schedule and send alerts to an email or through a pbx system. However, these tasks are not in the scope of this project. 

### 1) Capturing a brute force attempt through an elastalert. 
For this alert execution we ran the ssh login auxiliary brute force that is found within the Metasploit console. We used a VM located on Jon's desktop and attacked the a metasploitable box that is sitting outside our network on Bens desktop. We understand that this is backwards to a real attack as stated in Sprint 2 but given the infrastructure of Champlain's networks it is our best workaround. 

![](https://github.com/jhanyok-champlain/Cap-Stone/blob/master/brute%20force%20alerts.PNG)

We can see from the above output that the alert checked he last 10 minutes to see if there were an abnormal amount of ssh packets. This happened 6X the threshold as indicated by the 6 alerts. 

### 2) Capture the execution of a backdoor netcat listener through an alert. 
Again for this alert we are checking the last ten minutes and in production would setup a way to run the alerts on a schedule (probably every ten minutes.) We are using the same testing functionality as in part 1. Here is the output of the alert running and checking the past ten minutes for traffic on port 6969. This represents a port that would not see traffic normally. in a production environment we would see a range of ports that would not be used and could add more to make a list of ports that would if seen in netflow would trigger an alert. 

![](https://github.com/jhanyok-champlain/Cap-Stone/blob/master/netcat%20listener.PNG)

It is a little hard to see from the picture but we have one hit in the last ten minutes. Given this is a port we aren't suppose to see data we can assume it is malicious. We would also assume that the target machine is inside the network and does not get normal network traffic. 

### 3) Capture a DoS attack against our system from an alert. 
For the DoS attack we are using the same concept as above. We are however not going to test this exploit as it locks us out of the internet for around an hour. Also last time we did it it made us have to restart routers and logging servers. Because of these factors we will not run this exploit but given how the first two came out and that they all share similar structure we are confident that this one would work given the proper hardware. 