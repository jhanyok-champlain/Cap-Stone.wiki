## This page will be used to store information about out Project 1

**GNS3 Breaks if everything is not done in a very specific way that only GNS3 knows.**

### How to create a VM template.
Navigate to Edit>Preferences in GNS3

We want to use Qemu VMS and hit new.

For our case we want to run all VMS inside the GNS3 VM. 

Name it whatever, for this example we will use ``Ubuntu``

Make sure on console type to choose vnc, as this will give the visual output. 

We are going to choose New image under disk usage and create qemu file. Hit **Finish**

Go into configure on the new vm and select the proper iso file that you have of course downloaded.

#### How to download a windows 10 iso on a windows computer (Chrome)
1. Navigate to https://www.microsoft.com/en-us/software-download/windows10
2. Go to developer tools 
3. ************************
4. Change the following so that chrome thinks you are on a Mac. this will give you access to download the ISO without using the stupid windows tool. 
****************

## How to connect GNS3 to the internet

After setting up the vyos firewall we went to all devices selected cloud and are going to put the cloud interface on the GNS3 instance, as that is where our other computers live. (I want more RAMMMMMM), 

**Next step is very important** 

Hit configure on the Cloud, and in settings on the VMWare gui of GNS3 check to make sure the NAT interface has an IP address in association with an interface on the GNS3 shell.

From the information below we know to use the VMnet8 network for the cloud. 

***************
*************

Make sure to install image on vyos to keep changes when restarting.

**All computers username and pass is the operating system name**



