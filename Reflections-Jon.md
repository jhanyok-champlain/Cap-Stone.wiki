## Reflections for Jon

### Week 1
Week one was a little slow we were getting Netflow to work again and having trouble sending the logs to our elk stack. Also getting Ben setup remotely, he will be back the start of week 3. So far we trying to get ISOs for cisco routers. We are also in the process of getting pfsense and juniper on the GNS3 machine.

### Week 2
This week was slow most of it was spent trying to get ISOs for Cisco router into GNS3. We may have to do a workaround. The routers that we thought we were going to be able to use were not compatible with GNS3. The alternative that we see as of Friday on week 2 is purchasing Virl although that is $200 dollars and that would be the last resort for getting isos onto the GNS3 instance. We are going to put PfSense ono the GNS3 this weekend. 

### Week 3
Our third week has gone a lot better we are shifting our focus from GNS3 environment to hardware. We were able to get two more routers from Foster bringing our total up to three differnt routers to work with. We have Netflow coming from the VyOS router and will soon be taking Netflow from the PfSense and Cisco router that we got from Foster. We are also going to use a kali VM on our workstations to hack away at our environment.

We also met with Adam and Devin to discuss our progress and get advice for our project. The hardware should be an easier route moving forward. 

### Week 4
This week has been slower with my work picking up as I am doing training for a Job upon graduation. We have gotten a cisco and pfsense router from foster. We have not gotten the protectli box as of the 2/20 weekend. We will get that next week or possible 2/21. We have started generating Netflow in a very specific way. For our test we are watching a youtube video for 5 minutes. We will do this for all of the routers as an initial test. We have good documentation for what we are doing and will log the timestamps that we run each test at. 

### Week 5 
Overall Week 5 went very well. We were able to get Netflow into our ELK stack for the VyOS router. We then were able to analyze the Netflow we were seeing and start to get some ideas related to how to continue with the project. We setup a PfSense router and a Cisco router and were able to generate netflow from each of them but not able to send the data to ELK. This should not be a problem moving forward as we are getting plenty of good information from the VyOS router. 

### Week 6
Week 6 went well. Ben and I setup a Metasploitable VM on the ESXi server. We were able to look into the Netflow logs coming to and from the metasploitable box. We are using the VyOS router for the remainder of the capstone. We are having some trouble getting the correct ip addresses to show up, we belive there is a NAT issue when the VyOS router is sending NF to the NF collector. 

### Week 7
This week has been slower. I have had a lot of work responsibilities and test to take for certifications. For this project we have been working toward getting Ben setup with his VPN on the Metasploitable box. This has proven difficult as Metasploitable is very old and is no longer supported by the ubuntu libraries. This mean we cannot simple sudo apt-get install. If we want to install something we have to put it on another ubuntu box and wget the package from a separate source. We have been discussing possible attacks to carry out. So far we will be doing some attacks related to shells. The DDoS and the ones laid out in our Project section. 

### Week 8
This week was very productive! We were able to run all of our attacks and successfully find them in the Netflow logs generated to the ELK stack. Once there we investigated the packets and found some anomalies. Some easier and some more difficult. An easer one for example was an ssh brute force which is easy to spot when there are hundreds of authentication attempts in a short period of time. For a hard one we setup a netcat listener on the Metasploitable box to resemble a backdoor. We were able to find that a port being used that was out of the ordinary along with a long session time can point to suspicious behavior. Other than that a good week, it was very nice out and had some time to get outside. Thank you!

### Week 9-11
Slow weeks, Bens and I are basically working fulltime at this point and we have very little to report for these weeks. We talked about how we would go about doing our alerts which we will do through elastalert on the elk stack. In the coming weeks we will create the searches for the incidents we ran against our test system in the previous weeks. 

### Week 12-14
We finished up the remaining of sprint three. We used the Elastalert functionality that is recommended by ELK. It worked very well. In other news, finishing up all the assignments for school and still chugging along with my work. We will be finishing up our capstone this week. Thanks for a great year!