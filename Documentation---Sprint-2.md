---
### Task Write Ups
---
### 1) Create a Metasploitable VM to be Hacked
We have successfully installed a Metasploit able VM on the ESXi server which will be used as a testing machine to hack throughout the capstone project. This took a little bit of difficulty as the Metasploitable OVA file online is designed to be integrated with a server that has either vSphere of VMware workstation. The hard disk associated with he Metasploitable box was not compatible with the ESXi server. We changed the format of said disk using the 'vmkfstools' command on the ESXi server. the resource we used can be found [here](https://vsaiyan.wordpress.com/2017/11/19/solved-failed-to-open-disk-scsi00-unsupported-and-or-invalid-disk-type-7/), also linked in resources. 