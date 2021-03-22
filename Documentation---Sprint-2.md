--- 
### General Troubleshooting
---
We ran into some problems with capturing source and destination addresses from our metasploitablke server and our attack server. The problem being the source and/or destination showing up as the default gateway for traffic between our attack and metasploitable servers. The solution was resided in the VyOS flow-accounting configuration files which can be found below. We had to adjust the listening interface to use the virtual switch on the VyOS router.\
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/flow%20accounting%202%20vyos%20router.PNG) 

---
### Task Write Ups
---
### 1) Create a Metasploitable VM to be Hacked
We have successfully installed a Metasploit able VM on the ESXi server which will be used as a testing machine to hack throughout the capstone project. This took a little bit of difficulty as the Metasploitable OVA file online is designed to be integrated with a server that has either vSphere of VMware workstation. The hard disk associated with he Metasploitable box was not compatible with the ESXi server. We changed the format of said disk using the 'vmkfstools' command on the ESXi server. the resource we used can be found [here](https://vsaiyan.wordpress.com/2017/11/19/solved-failed-to-open-disk-scsi00-unsupported-and-or-invalid-disk-type-7/), also linked in resources. 

**Outcome:** This worked and we had a running metasploitable box on our server. We ended up using a metasploitable box hosted on ben's desktop which is located outside of our edge router's LAN because our netflow would record everything we needed if going outside the lan, but within it we were having trouble with addresses being collected in both ways. Using the metasploitable we have set up on ben's desktop we can now collect these logs of the attacks against it.

### 2) Backdoor (FTP)
For the backdoor attack we used a combination of an FTP vulnerability and a netcat listener hosted on a boot script (apache boot script). The FTP exploit is a backdoor in itself but we wanted to create a more permanent backdoor as well as something that is found in the wild more. Below is the configuration used to exploit the ftp service on the target server. Followed by the successful exploit.\
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/master/ftp%20backdoor%20options.PNG)\
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/master/ftp%20exploit%201.PNG)\
Next is the Kibana Flow file showing the ftp connection. \
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/ftp%20kibana%20info.PNG)

Once the ftp connection has been made an attacker could set up a Netcat listener on the target machine. In this example we ran the following command on the target machine, this could be added to a boot script such as apache. Following setup up the listener we connected to the target machine from the kali attack machine. \
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/cap2.3.JPG)\
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/netcat%20exploit.PNG)

Here is an image of the log in ELK showing the netcat listener. We used an obscure port as well as the packet sizes being similar to that of ssh. Additionally we notice that the event duration time was longer than normal request such as pings and http packets which have a very short duration time. 
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/backdoor.JPG)

**Outcome:**
Successful ftp backdoor connection then execution of netcat listener on port 6969 and the recorded logs of this occurring within ELK

### 3) Brute Force Attack
For the brute force attack we used an ssh auxiliary scanner on Metasploitable to find the password associated with the msfadmin account, the auxiliary scanner can be found [here](https://www.offensive-security.com/metasploit-unleashed/scanner-ssh-auxiliary-modules/). This account could have been found during recon of the OS or a number of other ways such as from a cat of the passwd file when executing the FTP backdoor. 

When executing the brute force attack we used the following configurations for the Metasploit auxiliary scanner. 

![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/ssh%20au%20scan%201.PNG)\
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/ssh%20au%20scan%202.PNG)\
Once running this configuration against the target machine we received the following password. ie, it was a successful brute force. \
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/ssh%20auth%20scan%20seccess.PNG) \
Within the Kibana search engine we can see a spike in ssh traffic on port 22. If in a production environment we change the ssh port used to connect to the target/production server then we would search for that port instead. Below is the chart showing a spike in ssh traffic and an example of one of the ssh packets. \
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/ssh%20auth%20kibana%20chart.PNG)\
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/ssh%20auth%20kibana%20data.PNG)

**Outcome:** Metasploit helped with the auxiliary scanner to bruteforce into metasploitable's SSH.

### 4) DOS Attack
To conduct our DOS attack we used a script on github called pentmenu provided by GinjaChris. The link to this can be found [here](https://github.com/GinjaChris/pentmenu), and is also located in our resources page. We ran it from the Ubuntu box inside our environment and actually booted ourselves off the network until we shut down the computer dosing it. We may have been affecting all of 194 Saint Paul, I'm not sure but we definitely captured the traffic and observed a massive spike within a matter of seconds. The first thing we did was download the script by cloning the github repository and "chmod +x" the bash script so it was executable. Once running, it was as simple as following menu options in the script and pointing it at a target IP to complete this attack. This attack sent over 30,000 packets in just a few seconds.

Here is a screenshot of the script menu interface. \
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/cap2.1.png)

Here is a screenshot of the influx of netflow logs from our DoS attack \
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/cap2.png)

**Outcome:** A successful (too successful) DoS against ourselves and the target. Logged into ELK nicely and was quite noticable. 

### 5) Remote Code Execution (Webshell)
For our remote code execution attack we decided to put a simple PHP webshell on our metasploitable box within the apache home directory (/var/www/html). With this on here, we ran cat /etc/passwd from our attacking kali linux box and was able to view the contents of the file on the remote machine with a curl request.

This is a picture of the contents of the PHP webshell which we used
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/shell.JPG)

This is a picture of the webshell attack working
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/remote%20code%20execution.PNG)

This is a picture of the activity being logged. 
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/image-dump/webshell%20kibana.PNG)\

**Outcome:** We were able to sucesfully run a remote code execution using a php web shell on a apache server. From what we collected this type of attack would be extremely difficult to spot using Netflow logs as http packets come in a wide range of sizes. 
