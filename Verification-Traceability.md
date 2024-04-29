
|Requirement     | Explanation     | Test Video|
|----------------|-----------------|-----------|
|1           |Redundant AD infrastructure using DC1 + DC2. One should be able to turn off DC1 or DC2, and still be able to manage AD and login via W1 + W2 + MGMT1. | [Test 1a](https://champlain.instructuremedia.com/embed/0b829138-76f2-4368-bb51-82e895a0fafd) [Test 1b](https://champlain.instructuremedia.com/embed/daaab723-b86f-4101-a15c-6bbf54660152)|
|2 |DHCP1 and DHCP2 should provide DHCP services to your LAN. They should also be redundant. Turn off DHCP1 or 2 and ipconfig/release and /renew from W1. |[Test 2](https://youtu.be/PUR1tiTjmXY)|
|3 |MGMT2 will be an Ansible controller system that can control your entire domain, with the exception of Windows workstations and the firewall. You should be able to run interactive commands against all these systems. |[Test 3]( https://youtu.be/k6xlkgzUYXU)|
|4 | Util will be a system that you can provision with a new application via MGMT2 and Ansible. It can also be used to assist in meeting other requirements. Deploy an application that has not been covered in class to util using an Ansible playbook.| [Test 4](https://youtu.be/qIgcS9h8lqA)|
|




Requirement 5)

MGMT1, DC1, DC2, DFS1, DFS2 and your workstations represent your Active Directory Infrastructure. Your domain should be your groupname.local. Join all windows systems to the domain and at least one of your Linux systems.

Requirement 6)

Create an AD security group called linux-admins. Members of this group should be able to sudo to root on one of your Linux systems (this has some implied sub-requirements).

Requirement 7)

Install docker and a wiki/application of your choice on docker. (NOT WORDPRESS!)

Requirement 8)

Requirement 9)

Requirement 10)

Requirement 11)

Requirement 12)

[Test 12](https://youtu.be/qIgcS9h8lqA)

Requirement 13)

Use Ansible to add a new Linux local user can be an SSH user or one with a password.

Requirement 14)

Use Ansible to add a new Windows domain user.

Requirement 15)

Document Build and Config for the systems and their services. Any relevant config should be in your repo and linked to appropriately from your Wiki.

Docker, DHCPx, DCx, MGMT2, DFSx and Util


Requirement 16)

Your Wiki should also contain your Test Plan in RVTM format. Ensure that the person responsible for deploying the service is documented as well as the test procedures. It is an excellent idea for the other team member to run the test to ensure the validity of the test procedure.


Requirement 17)

A professional demonstration using the screencasting software of your choice. You will need to experiment with this to determine the best way to present and capture as a remote team. Recording a google meet might be the most straight forward. Negative points will be assessed for a sloppy presentation.
















