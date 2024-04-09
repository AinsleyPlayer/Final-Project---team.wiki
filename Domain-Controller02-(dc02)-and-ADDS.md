# Milestone 1 
## dc02 (Redundant ADDS)
### In sconfig complete the following steps:  
1. Configure Network Settings
![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/113275031/f6318319-d3ca-47cf-a430-80e758ab2ed0)
2. Download and install updates  
3. Change hostname to DC02-TEAM (restart)
4. Join to team.local domain using team-adm user  
![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/113275031/6f046dee-7da5-418a-8d91-c0231ce30893)

## mgmt01  
### Add dc02 to mgmt01 server manager  
![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/113275031/e858e57a-7c0e-444e-9357-795c1b0fcd6a)
Ensure that dc02 is joined to the domain before adding to mgmt01  
### Install AD DS role on dc02
![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/113275031/d8e4f493-2536-4423-b593-deb5094a4f88)
Double-check that the destination server is set to dc02-team  
### Promote dc02 to domain controller
![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/113275031/faeaa57e-c69e-4b3a-b3de-0c48ad708dfc)
Select "Add a domain controller to an existing domain" for deployment operation. Use team-adm to add the controller. On the final page, click Install.
#### Confirmation that controller was added
![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/113275031/679efd08-e753-4876-aa59-6a4353b052a1)

## w01 + w02
### Add dc02 to alternate DNS on w01 and w02
![image](https://github.com/AinsleyPlayer/Final-Project---team/assets/113275031/c50a6bea-586a-484c-8318-2cb55989e7f9)





