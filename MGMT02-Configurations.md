# Milestone 2
## MGMT02 Configuration


Cable this box with a LAN cable, and log in with the default credentials. 


For this box (MGMT02) we will be using an Ansible controller system instead of how MGMT01 runs. This box can control the domain in its entirety (minus our Windows workstation box and our Firewall box). After Hostname Configuration, add the MGMT02 box to forward and reverse DNS lookup zones.

A full walkthrough of how to domain join MGMT02 to the domain can be found here:

https://www.redhat.com/sysadmin/linux-active-directory

***

## Netplan Network Configurations


Start off by adding a local admin user and a deployer user. 



![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/af1a9f2e-9b97-4104-bf85-7eeb50b47c33)


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/96700fb6-50ba-425c-8a71-6bad71037ba6)


Make sure to sudo the user by changing its group to sudo.


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/dcdcf640-ddd2-45c7-b7b4-fcb2708ba39a)



***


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


To change our hostname, still in the directory '/etc/netplan', run the command `sudo vi /etc/hotname`, and change the hostname from "Ubuntu" to "mgmt2-team"


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/478c0a61-c505-44c3-84ae-160430bce1ea)


After changing the name reboot the system to apply changes. 

***
## Ansible Install

To install Ansible on this box, run the command `sudo apt install ansible sshpass python3-paramiko`. 


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/f4afad59-dc84-4d6b-b09a-4d42e99d0c0d)


To see which version of Ansible you have, run the command `ansible --version`


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/7b745996-3ad1-4873-bafb-98fb92506a38)



***


Our SSH Keygen can be created/ found by running the command `cat /etc/sudoers.d/sys265`


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/96306002-7870-4c9f-865d-39f0dd4491ff)


