---
The goal of this part of the project is to get as many Netflow logs as possible that way we can begin to learn from them in future milestones/parts. Project two will setup our dev environment on a new super micro server. The goal for this part of the project is to setup Netflow logs in an environment that both Ben and Jon can access remotely. We are going to implement the following machine on an ESXI server.

---
### [Project Two Objectives](https://github.com/jhanyok-champlain/Cap-Stone/milestone/2)
---

| VM  | Purpose |
| ----| --------|
| GNS3 | This will hold multiple workstations and routers that will be used to emulate Netflow logs on an internal network. Both going outbound and internal|
| 2 X Ubuntu | The Ubuntu VMs will be used for remote access to the GNS3 environment. |
| SecurityOnion | This will host the ELK stack that will collect logs from syslogs server and use Zeek to capture logs to and form the internal environment. |
| Syslog Server | This will collect netflow logs from an external edge router as well as an internal vyos VM sitting inside GNS3. |
| Edge Router | This will be responsible for moving traffic between the SuperMicro server and the internet, also generate Netflow logs. 
| Hosts | [Windows, Kali, Ubuntu, SO, Metasploitable(Maybe)]|


The configuration of all these boxes will be our Project 2. 
---
Here is the initial network diagram which we will be following as we move our environment to the server.
![](https://github.com/jhanyok-champlain/Cap-Stone/blob/master/Capstone%20Project%202%20Initial%20Network%20Map.png)