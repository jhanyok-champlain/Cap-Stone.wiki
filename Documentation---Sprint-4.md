yes

### General
For testing our alerts we will do a similar process to sprint three where we take advantage of the built-in testing tools provided by Elastalert. The following will be run to capture the past ten minutes of data. 

![](https://github.com/jhanyok-champlain/Cap-Stone/blob/master/running%20brute%20alerting.PNG)\

From this we will get a prompt that shows us if our attacks are being picked up. We will run this test immediately after we get confirmation of the attack taking place. 

This is just testing in a production environment we understand that we would setup these alerts in a manner that would run them automatically on a set schedule and send alerts to an email or through a pbx system. However, these tasks are not in the scope of this project. 

### 1) Capturing a brute force attempt through an elastalert. 
For this alert execution we ran the ssh login auxiliary brute force that is found within the Metasploit console. We used a VM located on Jon's desktop and attacked the router which is located at 192.168.1.1 on our local network. 

### 2) Capture the execution of a backdoor netcat listener through an alert. 

### 3) Capture a DoS attack against our system from an alert. 

