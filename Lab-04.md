# Process
I had to start this lab by installing Putty and connecting to my dhcp01 server through that.  
Once I was logged in I installed dhcp with the command 'sudo yum install dhcp'.  
Once it was installed you have to configure the config file to work with our network settings.  
From there I had to start the service using systemctl. I think how to allow it to pass through the firewall.  
This was done by adding the service to the list of services under the 'firewall-cmd' command.


Way back in Lab 1 we configured our workstation with static IP addressing. Today we disable that are select  
'Obtain an IP address automatically' in the adapter properties. Make sure to release and renew your adapter and that should do it.

## Notes
This lab wasn't too bad, it was really straight forward and was really just basic configuring. 

It is important to remember to release and renew your lease however.

### DHCP Extra
You've heard of the DORA method, but get ready for the hottest acronym to hit the shelves since 1993, _**DIN**_ ..... Maybe not as cool as I thought

DHCP Decline  - This is used for declining a DHCP Request. This can be done for a number of reasons  
DHCP Inform  - This is a packet type used as a message to an end user for some reason. Whatever reason that may be.  
DHCP Nak  - This packet is used for negative acknowledgement, hence 'Nak' not 'Ack'. This is if an IPv4 address is already in use or can not be used for some other reason.  