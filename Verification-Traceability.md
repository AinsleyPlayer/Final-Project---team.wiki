

Create a redundant Active Directory infrastructure utilizing DC1 and DC2. Ensure that in the event of one of the domain controllers being powered down, AD management and login capabilities remain intact through W1, W2, and MGMT1. 



In your Active Directory Infrastructure, MGMT1, DC1, DC2, DFS1, DFS2, and your workstations wks01 and wks02 are essential components. Your domain should be named team.local (e.g., team.local). Ensure all Windows systems are joined to the domain, along with at least one Linux system. 



Ensure that DHCP1 and DHCP2 are set up to provide DHCP services to your LAN with redundancy. You should be able to deactivate either DHCP1 or DHCP2, and then perform an ipconfig/release and ipconfig/renew from W1 to test the failover.



MGMT2 is set to serve as an Ansible controller, overseeing your entire domain except for the Windows workstations and the firewall. It will enable you to execute interactive commands on all the specified systems.


















