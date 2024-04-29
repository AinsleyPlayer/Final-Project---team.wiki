# Final Milestone

Cable this box with a LAN cable.

After cabling this box login with default credentials.


***

## Netplan Network Configurations

Start off by entering into the netplan directory with the command `cd /etc/netplam` and enter into the file "/etc/netplan/00-installer-config.yaml" file and go into edit mode to change the IP, gateway, DNS, and our domain name. Save the file after changing it and run the command `sudo netplan apply`.

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/2e17dc6c-821a-4d0e-99a8-4b5cf24e8c10)

For this box, the addresses and configurations are as follows:

- IP Address: 172.16.1.5/24
- DNS: 172.16.1.12, 172.16.1.13
- Gateway: 176.16.1.2
- Hostname: docker01-team
- Host: team.local

To change our hostname to as mentioned above, use the command `sudo vi /etc/hostname` and change the name from its default "Ubuntu" to "docker01-team". 


***


To add a user with sudo privileges, run the command `sudo adduser team`, to add the newly created user to our admin group, run the command `sudo usermod -aG adm team` and `sudo usermod -aG sudo team`. 

Enter into the newly created "team" account with all its privileges by using the command `su - team`, and enter into the "/etc/cloud/cloud.cfg" file, change the name, write and quit, and reboot the system to make sure the name is changed. 

After your system is set up and your name is changed, add it to our forward and reverse lookup zones for our AD.


***


## Docker Install

We need to first update our packages that already exist before continuing forward, and run the command `sudo-apt update`, after doing this we may proceed to our first real order of business, which will be a semi-rapid fire of commands.

To allow for apt to use packages instead of using HTTPS, we need to run the command `sudo apt install apt-transport-https ca-certificates curl software-properties-common`,  to add the GPG key, we need to run the command `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`, To add our repo to APT sources we need to run the command `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable`. Lastly, run the command `apt-cache policy docker-ce` before installing docker offically with the command `sudo apt install docker-ce`.

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/90421152/797b1f3f-c18d-4fde-afa6-121b3917fba2)


Start docker with the command `systemctl start docker`, the `systemctl enable docker` and lastly, check that it's running with the command `systemctl status docker`.




***


## Docker Compose Install


We will start off by running the command `sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`, to make the software we need accessible to us, and then set our needed permissions with the command `sudo chmod +x /usr/local/bin/docker-compose`, and lastly to make sure all runs as it should, run the command `docker-compose --version`.

```
mkdir mediawiki

cd mediawiki/

vim docker-compose.yml
```

We then filled out the following docker-compose.yml file:

![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/114191684/d0ea87c8-6578-4343-86a1-26ab1d8e8568)

We decided to build our docker compose file from scratch so it could do exactly what we wanted without changing anything. We did use ChatGPT for help with syntax however but, everything else waas designed by us.

```
sudo docker-compose up -d
```

Now you can traverse to http://172.16.1.5 on any domain joined machine to configure mediawiki from there.

