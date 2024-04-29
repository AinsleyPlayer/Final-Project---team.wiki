# Milestone 3

Cable this box with a LAN cable, and start off by logging in with default credentials. 


***

## Network Settings Configuration

The first thing you will be asked when opening the box is to change the password for the admin account, make sure to take note of what this is.

To configure this box we will run the command "sconfig" and press the "2" button.

We will be changing this box's name to "dc01-team" and save this. To change the network settings press the "8" button, and then click the "1" option.

There should only be one network adapter to choose from, as we cabled this box with LAN, and then we will change the IP address to "172.16.1.20" and our Default Gateway to "172.16.1.2", our DNS servers being "172.16.1.12" and "172.16.1.13", and a Subnet Mask of 255.255.255.0.


dfs01:

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/1145fa33-32bc-4063-bf89-d7975cf6c981)


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/7c3910ed-5ae8-4b12-a28b-cbd9c08f9caf)


And now do the same thing with our dfs02 box, with the IP Address 172.16.1.21 and our Default Gateway to "172.16.1.2", our DNS servers being "172.16.1.12" and "172.16.1.13", and a Subnet Mask of 255.255.255.0.



dfs02:



![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/05ae255b-0e65-4e28-853a-f64931ff3953)

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/e343eb4e-2084-4a7c-b5b8-e27aed76193b)


After setting up the networks add both boxes to forward and reverse lookup zones on our AD box, and then add both of these boxes to our Server Manager within MGMT01-team.


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/b4e478d2-43bf-4ab6-97f2-ad5c02bdd869)


***

## File Server and DFS

We now want to install the file server role onto both of our boxes, and configure all of our required tasks for file sharing.

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/a6af5d17-9327-4819-bfc9-546272fdb1a6)

We need to install the DFS Management Tools feature as a Remote Server Admin tool on MGMT01 for our file services, along with the DFS Namespace and DFS Replication for our file and storage services within the box. Check to also install Group Policy Management Features, and then make DSF Replication server roles on both of our dsf01 and dsf02 boxes. Install and if needed, restart after it is successful. 


***
## Namespace

We are going to create a new Namespace through DSF Management (Server Manager > Tools > DSF Management), and install it. We are also going to create two folders with the paths \\dfs01-team\DFS, and \\dfs02-team\dfs02. We will also trigger a Replication Group after doing this. If all goes well you should be shown only green check marks.


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/191861e7-f018-4984-9729-18f37c2e71f6)


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/0f2812f8-0cd5-4125-bae6-3d2f7f5fb94b)

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/ad2e04dc-2a63-4623-b9d5-9b49f7464787)


***

## Group Policy




***

## Remote Desktop


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/139779c8-c108-43e3-813c-a2746834b9bd)


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/24d29835-7490-464a-877c-91d88e52e379)

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/c607a243-5df0-4c0e-9e0e-ee40dedd52ff)



***


## Wallpaper


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/1ba39684-635f-48fb-a585-cfbfd0ae7f3d)
