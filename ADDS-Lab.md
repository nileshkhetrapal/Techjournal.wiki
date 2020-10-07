# Creating an OU
Step 1-  Open active directory users and computers from tools. 
Step 2- Right click on the local domain and go to new.
Step 3- Select Organizational Unit
Step 4- To create more OUs all you have to do is right click on the OG OU and create new OU. 
## Creating Users within OU
Just right click the OU you want to add users to, then click new - users. 
## Adding a computer to the OU
To make it work, you need to assign a device to the OU. Do this by dragging and dropping the wks computer from yourname.local to the OU (computers). 
Note- Every OU needs to have an OU for accounts, computers and groups.

# Adding a new global security group
Step 1- Navigate to the "Groups" section in the newly created OU and click "New" then "Group"
Step 2- Name the group and click Ok
Step 3- Add users by double clicking the group and selecting "members" then "add" and typing in the names in the field given.
Step 4 - Click Ok, then Apply.
Note- Be as specific as possible when creating a group
# Creating a group policy
Step 1- In the server, go to "Tools" then "Group Policy Management"
Step 2- Select the OU and select "Create a GPO in this domain, and Link it here"
Step 3- Double click the policy to access the security filtering part of the policy. Adjust security filtering as needed. 
Step 4- Under the "delegation" tab at the top of the screen, select "Advanced"
Step 5- You are now adjusting what permissions the following group or users have. Checking deny for all domain computers for apply group policy will make the group policy apply to them. 
## Nuking the Recycling Bin
Step 1- In group policy management, right click the newly created policy and click edit. 
Step 2- Under User Configuration > Policies > Administrative Templates > Desktop, Find where it says "Remove Recycle Bin Icon from desktop" and right click and select "Edit" then at the top left, change the setting from "Not Configured" to "Enabled" and click apply and ok.
Step 3- Boot into a user to whom this policy had been applied to, and type gpresult /r into powershell to see what groups the user is a part of.
## Disabling Last Login on Computer 
Step 1- Under the new OU and under Computers, Create a new GPO called "DisableLastLogin"
Step 2- Double click on the GPO and set the Security Filtering to only be set to "Domain Computers"
Step 3- Right click the policy and select edit
Step 4- Navigate to Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options and click on it
Step 5- In the list, navigate to "Interactive Logon: Don't display last signed-in" and enable it.
    
note - use "gpupdate /force" and"gpresult /scope computer /r" if it doesn't work on it's own.
