## Reflections for Ben

### Week 1
This week Jon booted up the Ubuntu box and started chrome remote desktop so I could access our server environment from my home in Massachusetts. I will be retuning to Burlington next week, so working together on this will only get easier. We reached out to Adam and Aaron in hopes of snagging some Cisco ISO files. We did manage to get one through Adam, but it is not compatible with GNS3. We will be continuing that hunt throughout the week and speak to Adam further, hopefully ending up with an environment that is configured enough to begin our baseline testing and studies.

### Week 2
Well the ISO files we got from Adam don't seem to be compatible with GNS3. Online states that there are compatible ones, but not the ones we have access to. This was definitely the big issue we encountered this week, as the majority of the routers we wanted to use for our netflow research will not be usable in our current situation. This leaves me and Jon to think that we will need to use other company routers that are compatible with GNS3, or as a last resort, purchase Virl so we can emulate the Cisco proprietary Netflow. I don't really want to spend that much money on something when there are alternatives, so we may end up just working around this and altering some of our future tasks.

## Week 3
This week we had another meeting with Adam to discuss the issue we were running into with the ISO files that were not compatible. He worked with us to find ISO files that would be compatible. When we got these, we then put them into GNS3 and began our configuration but continued to run into issues with the VMs not running properly, sending logs properly, or even booting up properly. After some significant troubleshooting with GNS3, we have decided to switch directions. We have been spending more time troubleshooting GNS3 than we have actually studying the packets and focusing on what our project is truly about. From here on out, we plan on using HARDWARE that we are borrowing from Foster. On Thursday, we stopped by Foster and grabbed a Netgate SG-1100 router and a Cisco 1841 router. 

We currently already have a VYOS (maybe Juniper) edge router that is successfully tracking netflow from our computers and sending it to our logging server. Our plan is to conduct certain activities on our computers to generate netflow traffic on the VYOS router and log it to our server. We then want to replace that VYOS router with each of the other ones we borrowed, and repeat those same activities to generate the same (or similar) netflow logs. We want to see the differences between netflow produced by these three different routers, and will then continue moving forward with making observations and statistical analysis about the logs to see which pieces of netflow we want to focus on and work with in later sprints.

## Week 4
**Summary of accomplishments, tasks worked on, tasks completed** \
This week we began the process I laid out above in the second part of my week 3 reflection. Jon recorded a video demonstrating our past GNS3 progress (and lack thereof) and where we ended up leaving it. On Saturday night we cleared out all of our netflow logs then conducted the specified activities for netflow generation on the Edge router. We started with a ping to google, then watched a youtube video, then sent another ping to google. We then disconnected the edge router and put the Cisco 1841 router in its place. After configuring it to capture netflow and ship it to our ELK stack, we repeated the ping, watching of the video, then another ping. Tomorrow we plan on setting up pfSense router and repeating these tasks. 

**Issues encountered and how you addressed them** \
I went up to Foster on Saturday to grab the device that Devin left for us inside the classroom there. I was able to gain access to the building but my ID did not allow me into the room, so I was unable to retrieve it. Last time we went there the door was left open (or Jon's ID worked), I don't remember which exactly was the case. We will go up together on Sunday to grab the device and hopefully can get inside this time. If not, we will reach out to Devin. 

**Skills acquired or strengthened and lessons learned** \
We strengthened our skills involving the initial setup of physical hardware. We learned how to send netflow to our ELK stack on routers other than VYOS.

**Thoughts/ideas that may impact the next week of work on your Capstone** \
Hopefully we can gain access to Foster to grab this final piece of hardware. Other than that, I think we may want to generate a wider variety of traffic for netflow to add some diversification to our logs, such as setting up a VPN or using some PBX software to generate some VOIP traffic. These are not set in stone and aren't necessary, but it could be a nice addition if we get the time.

## Week 5
**Summary of accomplishments, tasks worked on, tasks completed** \
Finished up our sprint tasks and completed our demonstration video and live demo with Devin. Successfully collected netflow on all of the different routers but was unable to push some of it to our ELK stack. Analyzed different pieces of information and decided which could be useful where and began our statistical analysis and baseline of our aggregate data.

**Issues encountered and how you addressed them** \
Unable to push some of the logs into the ELK stack. We manually parsed through the information and learned what the logs had to offer. This took a bit more time but we still ended with a good result.

**Skills acquired or strengthened and lessons learned** \
Setting up netflow on multiple different routers. Learned a lot about the nitty gritty pieces of information that the logs contain.

**Thoughts/ideas that may impact the next week of work on your Capstone** \
None currently. Next week we start our next Sprint!

## Week 6
**Summary of accomplishments, tasks worked on, tasks completed** \
We set up a Metasploitable box on our server environment. We had to mess with the netflow configuration on our VYOS router relating to dNAT and aggregate egress traffic to be able to pick up the specific source IP addresses. We also needed to convert the metasploitable.vmdk into a vSphere ESXi friendly format. Initially it did not want to boot up because it was a metasploitable VM for VMWare Workstation and not ESXi. Once this was set up we wrote a bash script which curl and pings a list of different hosts from the metasploitable box and set it as a scheduled task using CRON to run every 5 minutes. We may add some wget functionality and ssh functionality within that script as well later on to add more diversity to our traffic.

**Issues encountered and how you addressed them** \
We ran into a few different issues along the way. The first issue was not getting our Metasploitable box to boot up. We solved this by converting the metasploitable.vmdk file into one which was formatted for vSphere ESXi. Once that was working, we ran into an issue with outdated apt repositories and files. Since Metasploitable is such an old version of Ubuntu (8) it is no longer supported for apt-get update. Due to this, we were unable to install docker on it which we wanted to use for a netflow generation script initially, and we also were unable to update some other things like cron. We were able to figure out how to use cron on that version of ubuntu using some different commands that worked with the version that was already installed. As for the traffic generation script, we opted for our own that we wrote which we can just run whenever and docker does not need to be on the system.

**Skills acquired or strengthened and lessons learned** \
It is hard to update files on a system which is so old that is meant to be vulnerable. I learned more about how to create CRON jobs and scheduled tasks within linux which was cool. 

**Thoughts/ideas that may impact the next week of work on your Capstone** \
We may work more on our script to add some other layers of network traffic. Other than that we are doing well so far.

## Week 7
**Summary of accomplishments, tasks worked on, tasks completed** \
This week I haven't accomplished too much on paper. Jon and I have both been quite busy with other things so this was slightly on the back burner. I worked on setting up further P2P VPNs using Zerotier so I can now directly access other boxes on the server. We still are working on getting that on the metasploitable box, but due to the outdated fork of linux it seems most things are quite difficult to install on it. When looking at the information in our ELK stack Netflow module, it is pretty clear what is going on most of the time with hosts involved and how often they're talking with external addresses and what not, but we have a configuration in our NetFlow exporter which seems to be making the IP addressing difficult to differentiate in some cases.

**Issues encountered and how you addressed them** \
The only issue we ran into isn't really a huge one, more of an inconvenience when searching our data. The IP addresses being recorded by our Netflow Collector in ELK is categorizing all Source IP addresses as our Default Gateway and not the addresses they are coming from. We are still able to find the true source addresses when looking at the details of each netflow packet, but it doesn't recognize this as a source address. I believe this has something to do with our Netflow configuration on our VYOS edge router, and we have changed it a couple of times now. The last change we added a different setting which we had previously not used and that made the addresses visible, but did not categorize them properly.

**Skills acquired or strengthened and lessons learned** \
Nothing to write home about this week. Simple research and troubleshooting.

**Thoughts/ideas that may impact the next week of work on your Capstone** \
We have to take it off the backburner soon to accomplish what we've got planned.

## Week 8
**Summary of accomplishments, tasks worked on, tasks completed** \
Finished our sprint 2 tasks. We did the different attacks and observed how our environment changed and what statistics changed after each attack was complete. We updated our github and recorded our demo video

**Issues encountered and how you addressed them** \
Networking was tricky when trying to do our attack within the LAN because netflow logging wasn't working well. We ended up installing metasploitable on my desktop which had a public IP address and used that as the target so it was going over the interface therefore being logged by netflow.

**Skills acquired or strengthened and lessons learned** \
Brushed up on my ethical hacking skills with doing these different hacks.

**Thoughts/ideas that may impact the next week of work on your Capstone** \
None currently.

## Weeks 9 - 11
**Summary of accomplishments, tasks worked on, tasks completed** \
Honestly, we didn't accomplish anything. This is not meant to be disrespectful or inconsiderate towards you or this class, we have simply been too busy. I started my position at Accenture midway through March and Jon has been significantly occupied with training for is position at NuHarbor. Balancing my time between work and classes is quite a task, and unfortunately this project fell out of my immediate focus.

**Issues encountered and how you addressed them** \
It's hard to run into issues when you aren't running.

**Skills acquired or strengthened and lessons learned** \
Not from this project, but my skills as a security analyst have definitely improved these past couple weeks through handling incidents at work.

**Thoughts/ideas that may impact the next week of work on your Capstone** \
Well we still care about our grades and don't want to put to waste our hard work up until this point, so we will definitely be putting the time in to complete our tasks for this Sprint (and the last). I have been training full time at work, so this definitely has been and will continue to impact the amount of time I have to spend on my classes, but we'll make it work.

## Weeks 12 - 15
**Summary of accomplishments, tasks worked on, tasks completed** \
In these last few weeks we were able to install and configure Elastalert on our server. This would intake information from our ELK stack and generate an alert once a specific threshold of log traffic is breached. We were also able to refine and test these alerts in Sprint 4.

**Issues encountered and how you addressed them** \
We didn't run into any substantial issues.

**Skills acquired or strengthened and lessons learned** \
I haven't really learned or strengthened too much other than becoming more familiar with Elastalert.

**Unexpected twists or unfinished work associated with your project** \
There were a couple of these along the way. The first unexpected twist is we went from virtualization to hardware. The second twist was when our netflow configuration's refused to cooperate with us. The third twist was when we DoS attacked ourselves and had to hard shutdown the server hosting the VM that was running the attack. Unfinished work is we were never really able to get a generalized version of these alerts. The alerts worked for our own personal environment but there is always going to be differences from environment to environment which would require altering of the alert rules.
