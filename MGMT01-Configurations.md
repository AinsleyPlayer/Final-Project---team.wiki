# Milestone 1

## Mgmt01 Configurations

Cable this box with a LAN cable.

We will enter into our W01 box by using default credentials at first, then change the PC name to mgmt01-team, then add a new local admin user by typing in "lusrmgr.msc" and adding a new user, then adding that new user into the Administrators Group, and make sure the password never expires, and disable the default "champuser" account.

We will configure our IPv4 manually via the control panel. Opening Control Panel, navigate to IPv4 (Control Panel> Network and Internet > Network and Sharing Center > Ethernet0 > Properties > IPv4 Properties > Internet Protocol Version 4), and change your IP, DNS, default gateway, and subnet. 

For this box, the addresses and configurations are as follows:

- IP Address:172.16.1.14
- Subnet Mask: 255.255.255.0
- Default Gateway: 172.16.1.2
- DNS: 172.16.1.12


<img width="233" alt="image" src="https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/d2c63e4d-509b-401c-bd43-52d5299f4ee3">



***


## Joining the Domain

To join the domain on our mgmt01 box we need to go to Computer Name/Domain Changes (Control Panes > System and Security > System > Change Settings > Change) click on the Domain section of "member of" and change it to "team.local", then reboot and log in as the domain admin.

Go into the Server Manager GUI and mgmt01-team should be able to be seen in the "All Servers" area. 

In the top right corner there should be a "manage" button, from there click on "add rolls and features" then "features" then make sure you have, and install the following.


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/c654a7e1-eb98-444b-aa7d-6977a936b6d5)



***

## Add DC01 to Servers

If your installation of tools was successful we will add dc01 to the list of servers. 

By right-clicking on "All Servers" navigate to "Add Servers" type in "dc" and click "find now" for dc01 to show up, click on the file server's hostname and add. 


***

## AD Users

We will be adding a normal user and a named domain admin user.

Navigate to "manage" then "add roles and features" then "features", and add AD DS and AD LDS Tools (Remote Server Administration Tools > Role Administration Tools). Search for and enter Active Directory Users and Computers. Add a new user (team.local > Users > New > User) and add both a normal and named domain admin user (add a -adm to the end to make it easier to find etc).


***

## DNS 

Navigate to DNS Manager (Server Manager > DNS > dc01-team) and go into "Reverse Lookup Zone" and click "New Zone" to create a new one with the network ID of "172.16.1".


Click into "Forward Lookup Zone" and into "team.local" and enter every Virtual Machine you have (w01,w02, etc.), refresh, and double check they were successful by going into "Reverse Lookup Zone" and checking all of the VMs show up there as well.

