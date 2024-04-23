# Milestone 2
## MGMT02 Configuration


Cable this box with a LAN cable, and log in with the default credentials. 


For this box (MGMT02) we will be using an Ansible controller system instead of how MGMT01 runs. This box can control the domain in its entirety (minus our Windows workstation box and our Firewall box). 


***

## Netplan Network Configurations


Start off by adding a local admin user and a deployer user. 


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/af1a9f2e-9b97-4104-bf85-7eeb50b47c33)


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/96700fb6-50ba-425c-8a71-6bad71037ba6)


To change our network information, enter into the file "/etc/netplan/00-installer-config.yaml" file and go into edit mode to change the IP, gateway, DNS, and our domain name. Save the file after changing it and run the command `sudo netplan apply`. 


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/b3569687-4017-4b41-b233-b512bb1ad533)



For this box, the addresses and configurations are as follows:

- IP Address:172.16.1.99
- Subnet Mask: 255.255.255.0
- Default Gateway: 172.16.1.2
- DNS: 172.16.1.12

To check that all of our configurations saved, run the command `ip a` within the `/etc/netplan` directory.


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/3e4ad71d-5b64-48f4-9923-d3e263beebe5)




## Hostname Change


To change our hostname, still in the directory '/etc/netplan', run the command `sudo vi /etc/hotname`, and change the hostname from "Ubuntu" to "mgmt2-

***

## Test Video

https://youtu.be/XPDgUZ6Efl8
