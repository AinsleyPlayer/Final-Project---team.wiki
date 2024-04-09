# Milestone 1 


## Firewall Configuration 

Cabling for firewall will include both WAN and LAN cables, which you can edit by chicking "Edit Hardware" in VCenter.


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/6fba70be-9f5a-46a9-be2d-8a8963ce1bb7)


When you have entered into your firewall box, change the WAN interface to em0(10.0.17.51) and and the LAN interface to em1(172.16.1.2), and click "no" to assign VLANS. Our upstream gateway is 10.0.17.2.


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/be0744cb-3d87-4198-8cad-f12ca0d10cf1)


***

## Workstation01 Configuration

Cable the w01 box with a LAN cable.


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/770f9ce9-7ba1-4d21-bd4e-b7c79529926d)


We will enter into our W01 box by using default credentials at first, then change the PC name to w01-team, then add a new local admin user by typing in "lusrmgr.msc" and adding a new user, then adding that new user into the Administrators Group, and make sure the password never expires, and disable the default "champuser" account.


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/bae0b6de-8884-46e3-b1ca-bbb2d459b8c4)


We will configure our IPv4 manually via the control panel. Opening Control Panel, navigate to IPv4 (Control Panel> Network and Internet > Network and Sharing Center > Ethernet0 > Properties > IPv4 Properties > Internet Protocol Version 4), and change your IP, DNS, default gateway, and subnet. (Until you configure your AD DNS and add this computer to the domain, place 8.8.8.8 as your DNS).

For this box, the addresses and configurations are as follows:

- IP Address:172.16.1.50
- Subnet Mask: 255.255.255.0
- Default Gateway: 172.16.1.2
- DNS (after joined domain): 172.16.1.12
- Alternate DNS(after joined domain): 172.16.1.13


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/e610adcf-9b0d-4d4f-af9e-345aa652d603)


***

## PFSense

Still within the w01 box, go into a browser and go to the website https://172.16.1.2 or your LAN IP and configure PFSense. Make sure that the password you set for recovery is written down somewhere. 


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/8c6b4b5d-275c-4c1c-8c5e-14fd8a7b1a07)




***

## Workstation02 Configuration

Cable this box with a LAN cable.


We will enter into our W01 box by using default credentials at first, then change the PC name to w02-team, then add a new local admin user by typing in "lusrmgr.msc" and adding a new user, then adding that new user into the Administrators Group, and make sure the password never expires, and disable the default "champuser" account.


We will configure our IPv4 manually via the control panel. Opening Control Panel, navigate to IPv4 (Control Panel> Network and Internet > Network and Sharing Center > Ethernet0 > Properties > IPv4 Properties > Internet Protocol Version 4), and change your IP, DNS, default gateway, and subnet. (Until you configure your AD DNS and add this computer to the domain, place 8.8.8.8 as your DNS).

For this box, the addresses and configurations are as follows:

- IP Address:172.16.1.149
- Subnet Mask: 255.255.255.0
- Default Gateway: 172.16.1.2
- DNS (after joined domain): 172.16.1.12
- Alternate DNS(after joined domain): 172.16.1.13


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/02b207fd-cffb-4075-9c92-6c41b63fb18d)


