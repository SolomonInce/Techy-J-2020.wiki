# General
Starting out with this lab I had to configure the network adapters for the active directory. Then I had to go through and change the network settings. This was done by doing the following:

-Control Panel  
-Network and Sharing Center  
-Change Adapter Settings  
-Choose Ethernet Adapter  
-Properties  
-IPv4  
-Enter Network Info  

After a quick rename and reboot we are all set to continue.
I added a role to the server by going through the basic setup, making sure to check to 'Active Directory Domain Services' and installing it to the server. Also making sure to check the option box where it will reboot on a restart request.

I then restart the machine with a configured root domain. I now log into the machine under the domain of solomon.local.

Next I had to set the domain names to an accompanying IP address through the DNS manager. This is done by adding to the Forward Lookup Zone, and also adding a zone to the Reverse Lookup Zone. Here I add and update fw01 and ad01.

Next I go through the workstation and make sure to add that workstation to the solomon domain. After a quick reboot of the workstation, we can check with the ad01 server and see that the computer is under the solomon domain.

## Notes
This lab was not too bad at all. I found it to be easy with no real problems. Getting the DNS set up was not hard, and similar with that of the users and domain.

### Interests
-I liked working with creating users. It gave me insight to the way that a proper company would do such a thing.