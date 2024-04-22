# Milestone 2
## Network Settings Configuration

We will be running the command 'nmtui' to go into and configure our network. We will change our hostname to dhcp01-team, then edit our connection/network. 

- IP Address:172.16.1.11
- Subnet Mask: 255.255.255.0
- Default Gateway: 172.16.1.2
- DNS: 172.16.1.12 and 172.16.1.13
- Domain: team.local


***


## DHCP01-team Redundancy Configurations

For our redundancy configurations, we will run a series of commands, starting off by installing dhcp with the command:

`sudo yum install dhcp -y`

Enabling dhcp:

`systemctl enable dhcp`

Adding the service to our firewall (adding the '--permanent' is important, as it makes it a permanent change):

`sudo firewall-cmd --add-service=dhcp --permanent`

Add the TCP port 647:

`sudo firewall-cmd --add-port=647/tcp --permanent`

And lastly, reload the service to get everything implemented as we want it to be:

`sudo firewall-cmd --reload`


***


We next need to go into oyr DHCP config file and make a failover peer along with a pool to host our IPs.

The file should be located at "/etc/dhcp/dhcpd.conf'

Configure the following:



![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/ccc38f0b-afa1-4e93-a316-895c17329ad9)



Lastly, restart the dhcp, and everything should be implemented properly. 

## Redundant DHCP Test Video

https://youtu.be/PUR1tiTjmXY