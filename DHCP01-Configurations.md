## Network Settings Configuration

We will be running the command 'nmtui' to go into and configure our network. We will change our hostname to dhcp01-team, then edit our connection/network. 

- IP Address:172.16.1.15
- Subnet Mask: 255.255.255.0
- Default Gateway: 172.16.1.2
- DNS: 172.16.1.12
- Domain: team.local

## DHCP01-team Redundancy Configurations

For our redundancy configurations, we will start off by installing dhcp with the command  

'''

 sudo yum install dhcp -y


'''


