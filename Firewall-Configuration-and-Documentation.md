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


We will enter into our W01 box by using default credentials at first, then change the PC name to w01-team, then add a new local admin user by typing in "lusrmgr.msc" and adding a new user, then adding that new user into the Administrators Group, and disabling the default champuser account.


We will configure our IPv4 manually via the control panel. Opening Control Panel, navigate to IPv4 (Control Panel> Network and Internet > Network and Sharing Center > Ethernet0 > Properties > IPv4 Properties > Internet Protocol Version 4), and change your IP, DNS, default gateway, and subnet.

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/134c5376-f838-4960-b158-d5c7d7595592)




and configure our PFSense.

The IP address for w01 is 172.15.1.50 and runs on Windows 10



