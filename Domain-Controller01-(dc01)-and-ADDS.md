# Milestone 1

## Domain Controller01 Configuration

Cable this box with a LAN cable.

The first thing you will be asked when opening the box is to change the password for the admin account, make sure to take note of what this is. 

To configure this box we will run the command "sconfig" and press the "2" button. 

We will be changing this box's name to "dc01-team" and save this. To change the network settings press the "8" button, and then click the "1" option. 


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/91b22047-378c-41b0-a426-a172d7c58c1c)



There should only be one network adapter to choose from, as we cabled this box with LAN, and then we will change the IP address to "172.16.1.12" and our Default Gateway to "172.16.1.2". 


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/2283ea66-5aff-4683-bda0-57a1d9a4521e)



After saving that, click the "2" button change your DNS to "172.16.2" save, and exit by clicking the "4" button. Configure your time zone by pressing the "9" button and changing it to EST.


***

## AD/DS / Domain Configurations

Make sure everything is set up correctly by trying to ping. If you can't ping, go back through the steps and/or troubleshoot.

To start setting up or AD=DS and Domain we will start PowerShell by typing in "powershell" into the CLI. We will be downloading the services by running the command "Install-WindowsFeature AD-Domain-Services -IncludeManagementTools". 


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/52259e28-fbe4-4566-a040-52ae047f6fd4)


And run the command "Install-ADDSForest -DomainName team.local"

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/21b07d76-36a2-4eb6-b880-6fe48cd42ac4)

After successfully installing both, add both the w01, w02, boxes to join the domain, along with mgmt01 etc.
