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


After setting up the networks add both boxes to forward and reverse lookup zones on our AD box
