--- 
### General Troubleshooting
---
We ran into some problems with capturing source and destination addresses from our metasploitablke server and our attack server. The problem being the source and/or destination showing up as the default gateway for traffic between our attack and metasploitable servers. The solution was resided in the VyOS flow-accounting configuration files which can be found below. 

---
### Task Write Ups
---
### 1) Create a Metasploitable VM to be Hacked
We have successfully installed a Metasploit able VM on the ESXi server which will be used as a testing machine to hack throughout the capstone project. This took a little bit of difficulty as the Metasploitable OVA file online is designed to be integrated with a server that has either vSphere of VMware workstation. The hard disk associated with he Metasploitable box was not compatible with the ESXi server. We changed the format of said disk using the 'vmkfstools' command on the ESXi server. the resource we used can be found [here](https://vsaiyan.wordpress.com/2017/11/19/solved-failed-to-open-disk-scsi00-unsupported-and-or-invalid-disk-type-7/), also linked in resources. 

### 2) Backdoor (FTP)

### 3) Brute Force Attack
For the brute force attack we used a auxiliary scanner on Metasploitable to find the password assocated with the msfadmin account, the auxilary scanner can be found [here](https://www.offensive-security.com/metasploit-unleashed/scanner-ssh-auxiliary-modules/). This account could have been found during recon of the OS or a number of other ways such as from a cat of the passwd file when executing the FTP backdoor. 