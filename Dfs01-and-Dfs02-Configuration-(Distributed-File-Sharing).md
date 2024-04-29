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

For this Group Policy, we want it to be a computer OU for our Linux boxes. This group name will be named "linux-admins", with a global scope and a security group. 

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/9a753b88-5af1-40ed-b54d-c4e15a8d69cf)

We next want to add a new user.

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/896bf65b-abe1-4490-aeeb-2069dbcc183b)

Make sure both are a member of the Active Directory Domain Services Folder.

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/25ec46fa-be6c-495e-8cab-06d7c141e20e)


Add a new OU and name it "linux-boxes"

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/217827d2-d0ba-4c1b-9173-4b9eadc77782)

And add the new group to this OU.

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/e18c8e97-a301-4492-a63b-9a96ecd17cca)


Along with delegating the following tasks

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/38d17768-a582-446a-9031-cf8a6cba4aeb)


If your group was successfully made, you should be able to "sudo -i" and check that it was made.


![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/c02a5146-4ae2-4649-a201-a6e606c78434)



***


## Wallpaper

To make our wallpaper accessible and shared, we are going to add it to our DFS share. Within DFS Share, we are going to save the image that we want as our wallpaper into that folder, along with its network address. 

Start out by making a new OU, which you can name as you see fit, as long as you know it is for the corporate wallpaper, and move MGMT01 into this newly created OU.

Next, we need to go into our Group Policy management and create a GPO within our corporate wallpaper inside of that domain, linking it here. After you have created this we need to edit our policy settings, enable the policy, and put our network path into the box, click on the "apply" button.

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/1ba39684-635f-48fb-a585-cfbfd0ae7f3d)

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/8f800dd5-470e-4e7b-8823-481f2d2d785f)


We need to make sure that this policy is being applied to computers and not users. Add a Loopback policy from the Group Policy section, and edit the Configure User Group Policy Loopback processing mode, and enable it with the Replace mode.