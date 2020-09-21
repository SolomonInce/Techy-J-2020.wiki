# General
To start out this lab I had to set up the CentOS linux system. This was done by using the 'nmtui' tool to configure the network settings through a GUI. I wanted to make sure to change 'Automatic' under IPv4 to 'Manual'. Then from there making sure to fill in the fields as needed.

Once in the linux machine I made sure to make a user and add them to the 'wheel' group to avoid using root.

After doing that I added the linux machine to the domain in the AD01 machine. Making sure to add both A and PTR records.

Then, from WKS01 I connected to the dhcp01(centos) machine by ssh. From there I messed with the bash history as well as other commands.

## Notes
This lab wasn't too bad, but I just had to make sure to change the setting 'Automatic' to 'Manual' under IPv4 in nmtui.

### Interests
I liked being able to easily add a machine to a domain!
It is really interesting to do all of this very quickly!