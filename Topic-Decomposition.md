![](https://github.com/jhanyok-champlain/Cap-Stone/blob/master/MindMap%20Capstone%20(1).png)

---
# `Decomposition`
---
### `ELK STACK`
---
##### This will not be insanely difficult because both of us are actively learning about ELK as the year goes on in either internship or classes, but it will still be a challenge to add our own ideas, alerts, searches, dashboards, scripts, etc. to this stack.

##### Alerts? Alerts to either phone, email, or wherever when certain attacks are detected.
##### Custom Crafted Searches - Our APT research may help us craft specific searches in ELK to find information that otherwise wouldn't be obviously important.
##### Security scripts? Possibly write scripts that when something is detected will be ran to counter said attack. Possibly a script for whitelisting a given IP address when it tries to make an unauthorized connection more than X amount of times in a given period of time.
##### Dashboards - Display averages over time of different data we collect.

---
### `RESEARCH APT groups / attacks and modus operandi`
---
##### Determine possible precursors to attacks through netflow monitoring - This will help us create useful dashboards and retrieve statistics that are actually useful.
##### Determine patterns that occur when an attack is happening - If we can determine attack patterns regarding netflow, we could try and write scripts to counter or neutralize these threats which ELK would run when something was detected.

---
### `Rsyslog Server`
---
##### This server will be the rsyslog server which should receive logs from most of the hosts on the network, then push them into ELK. This server may also be able to intake all network related logs from the proxy server, but unsure of that yet.
---
### Different variations of SIEMS to gather data for ELK. Zeek? Solarwinds? Velociraptor?
---
##### Most likely will try to incorporate other SIEMS into the network to send to ELK, but not familiar enough with ELK to know it's capability and what is necessary and what is not.
---
### `Firewall / Router`
---
##### The firewall will provide very important information, as connections to and from the LAN and ENDPOINTS will occur here. 
##### This is important to include devices that could be vulnerable. It may be tasking to find a relevant IOT device or mobile device with a vulnerability that has not been patched. We want to include hosts that we can then use later as the victims of attacks that we conduct and create alerts for.

---
### `Proxy Server`
---
##### The proxy server will be able to monitor network traffic entering and exiting and know the specifics. This may be able to send directly to ELK or may need to send to rsyslog server to then send to ELK. It might make more sense to have all logs that can be sent to rsyslog coming from one server, but this is not a decision for now.

---
### `LAN`
---
##### This is going to be the primary environment which we monitor netflow for this project
 
---
### `Active Directory`
---
##### General AD rules / GPO that might be found within a small enterprise network.

---
### `File Server`
---
##### A shared file server where employees store data.

---
### `Web Server`
---
##### Website which could be accessed from the internet

---
### `Mail Server`
---
##### Mail server for employee email creation and communication. Could be used in a phishing attack which we may try to find an alert that could detect it.

---
### `X number of Windows Hosts`
---
##### Hosts are necessary within a network for the employees to use. Unsure of how many to use yet. Maybe even add some variation of Linux hosts IE Linux Mint?

---
### `Remote Employees`
---
##### We definitely want a host that would be connecting remotely, especially considering the timing of this project and the sudden prevalence of remote work / school during.

---
### `Additional hosts / servers / mobile devices / IOT devices? Who knows!`
---
##### This is important to include devices that could be vulnerable. It may be tasking to find a relevant IOT device or mobile device with a vulnerability that has not been patched. We want to include hosts that we can then use later as the victims of attacks that we conduct and create alerts for.
---