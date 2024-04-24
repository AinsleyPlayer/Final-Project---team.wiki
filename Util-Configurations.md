## Util Setup

We will first be cabling this box via a LAN cable, and start off by logging in with the default credentials. 

We will be running the command 'nmtui' to go into and configure our network. We will change our hostname to dhcp01-team, then edit our connection/network.

- IP Address:172.16.1.15
- Subnet Mask: 255.255.255.0
- Default Gateway: 172.16.1.2
- DNS: 172.16.1.12 and 172.16.1.13
- Domain: team.local

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/5aaa62e5-7f40-499d-b47f-798bb59b951b)


Exit out and use the command `systemctl restart network` to make sure that everything saves and runs, and change the root user's password for good measure. 



Side note: disable the root ssh login access inside of the sshd_config file via the PermitRootLogin section changing it from "yes" to "no". Write and quit this file and restart, then start the sshd service.


***

## Adding Util to DNS

Click into "Forward Lookup Zone" (as shown previously in the MGMT01 section) and into "team.local" and enter in the Virtual Machine, refresh, and double check they were successful by going into "Reverse Lookup Zone" and checking that the VM showed up there as well.


***

## Joining the Domain

To join the domain, run the following commands:

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/62d43f11-726c-40df-a2f0-525c29d3b927)

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/d7923db2-1d48-423b-91cb-5bba9863dbe7)



***

Setting up our Ansible none on our util box:

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/14beb4fd-af05-4dfd-861e-c32c08262fe7)


## Test Video
https://youtu.be/Kb9Coyhjx7g