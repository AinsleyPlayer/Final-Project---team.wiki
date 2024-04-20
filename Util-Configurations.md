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



