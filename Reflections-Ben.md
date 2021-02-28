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
Hopefully we can gain access to Foster to grab this final piece of hardware. Other than that, I think we may want to generate a wider variety of traffic for netflow to add some diversification to our logs, such as setting up a VPN or using some PBX software to generate some VOIP traffic. These are not set in stone and aren't necessary, but it could be a nice addition if we get the time.\

## Week 5
**Summary of accomplishments, tasks worked on, tasks completed** \
Finished up our sprint tasks and completed our demonstration video and live demo with Devin. Successfully collected netflow on all of the different routers but was unable to push some of it to our ELK stack. Analyzed different pieces of information and decided which could be useful where and began our statistical analysis and baseline of our aggregate data.

**Issues encountered and how you addressed them** \
Unable to push some of the logs into the ELK stack. We manually parsed through the information and learned what the logs had to offer. This took a bit more time but we still ended with a good result.

**Skills acquired or strengthened and lessons learned** \
Setting up netflow on multiple different routers. Learned a lot about the nitty gritty pieces of information that the logs contain.

**Thoughts/ideas that may impact the next week of work on your Capstone** \
None currently. Next week we start our next Sprint!