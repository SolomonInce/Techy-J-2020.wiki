# General
My network for the firewall is set up as the following.

WAN -> 10.0.17.116/24
LAN -> 10.0.5.2/24

To do this I navigated through _Pfsense_ to configure the network adapters as well as to set the addressing accordingly.
After connecting the firewall to the WAN, I was able to ping outside networks.

When setting up the connections on the workstation I had to find my way through the network settings and set the following:

`-Check "Use the following IP address"`
`-IP Address:            10.0.5.3`
`-Subnet Mask:           255.255.255.0`
`-Default Gateway:       10.0.5.2`
`-Check "Use the following DNS server addresses:`
`-Preferred DNS server:  10.0.5.2`
`-Alt DNS sever:         Blank`


## Notes
I had a lot of trouble with this assignment in the realm of configuration. At some point through the assignment I lost internet connection "randomly" only to have to reconnect later for some unforeseen reason, likely my own doing though. So much so that I had to reset the NIC on the workstation, still to no avail.

A reboot and reset of both the workstation and firewall fixed the problem, and I was back on my way to pinging networks.

### Interests
-I am glad to be working with vsphere more. I took time with it in my internship at the LCDI. I hope to learn more with it in the realm of network environments.

-I am interested in the firewall configuration process and I would like to see more in the realm of setting up policies. Such as mentioned in this [documentation.](https://docs.joyent.com/public-cloud/network/firewall/cloud-firewall-examples)

-Lastly I am looking forward to really getting more comfortable in an environment such as this. The work is very confusing to me, even after spending most of my life behind a screen. However, getting to work with the things that I always take for granted, is really cool. Seeing how routing works by configuring it myself is awesome and I hope to see more of it soon.