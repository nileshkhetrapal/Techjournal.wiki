Welcome to the Techjournal wiki!
# Techjournal
## SYS255
### Initial Entry
This course is the beginner's guide to system administration and management. This course goes over several basics and will probably be the first time I encounter most of the problems I will have to do deal with in the future. We are going to be working with virtual machines. 

### LAB 1- Setting up a firewall for a windows workstation
This lab uses Pfsense firewall to be connected to the windows machine. 
Step 1- Make sure your firewall is cabled properly. It needs to be on the same lan as the host machine. 
Step 2- Assign interfaces. Press 1 and go for it. Put in your mac addresses and assign wan as your em0 and your lan as your em1. Don't configure vlans unless you need to. Just hit enter when it asks for optional interface. If it just stops working afterwards and doesn't give you the ability to select an option again, wait 2 minutes then send ctrl+alt+delete. It seems to restart the system. Make sure to confirm that your previous settings are still in place when you reboot. Note that it will take like 5 minutes to reboot. 
Step 3- Set IP addresses. Hit 2 and fill out your wan address first and then your lan address. You don't need DHCP, IPV6 or HTTP (USE HTTPS). 
Step 4-Configure IP on the windows host machine. Make sure you are admin on the machine. To do that just go to lusrmgr.msc (You'll have to type out the whole thing) and add a user. Once you've filled the form it will reset to zero, just close the form prompt and your new account will appear. Then add your account to the administrator group. Do this by hostname\Administrators.
Step 5- Open Pfsense on your workstation by typing the ipaddress of the firewall. Set the hostname to fw1-yourname and the domain name to yourname.local. Set the primary dns to 8.8.8.8
Step 6- The only thing you need to do more is configure the wan by unchecking "Block private networks from entering via WAN". That's all you need to configure now.

Extra tips - Use -c to tell the ping command how many times you need it to ping the address.
Use -h to tell how many hops the tracert command needs to take.  
### Lab 2- DNS + ADDS
This lab uses a windows server to setup a local domain and DNS server. 
Step 1- Make sure that the workstation (WKS) can ping the domain host. Make sure that the firewall and the wks are on the same network as the server. 
Step 2- Set the appropriate IP address for the machine. It can just about anything that is not already used in the network. The gateway has to be the firewall (if the firewall and the server are not on the same network then this will not work). The dns should be the firewall as well. Make it visible and make sure you set the appropriate name. 
Step 3- Use powershell to make sure that the name has been set appropriately and ping a website to make sure you have internet connection. 
Step 4- Add roles and features from the manage menu. The only thing that is not default is checking active directory domain services in add features. Restart the computer. 
Step 5- Your flag shaped icon should have a warning for post deployment configuration, click on it and open the link. Create a new forest for this lab. Name it yourname.local. Set a DSRM password, it will be used in production in case something goes terribly wrong. 
note- ignore the dns error
Step 6- reboot and login as domain admin, if you are not a domain yet, login as the machine admin. 
Note- Your network setting may have changed a bit, the DNS server may point to 127.0.0.1. This is okay, its just doing its own dns resolving before sending it to fw01.
###How to add a DNS record
Step one- Open dns manager. 
Step 2- Go to forward lookup zones and right click on the named folder. Add A record.
Step 3- Fill out the necessary details. Enable ptr record. 
Note- you don't have to be exact with the name, if you want to be able to fw01 from the name firewall, just name it firewall. The ip needs to be exact though. 
Step 4- Setup the reverse dns. You will have to open the record filed in step 3 and the original host record to check and uncheck the ptr record. This will create a ptr record easily.
####Create named domain users on the server
Step 1- Go to active directory users and computers. 
Step 2- Go to users and add another user.
Note- to be able to rename the user, you will have to right click and change the name to have two users with the same name. 
Step 3- Right click on the user and select add to a group. This will let you add the user to any group, make sure your spelling is right, feel free to use the check names for the same. 
####Prepping the workstation
Step 1- Change the DNS to the server
DON'T USE THE WIZARD, IT IS NOT GOOD AND WILL TAKE ALOT OF TIME
Step 2- Make sure the name is changed here- control panel/system and security/ system/ system properties/ computer name & domain changes. 
Step 3- Add to the domain. NOT WORKGROUP
Step 4- Restart and eat a cake.
Note- Your PC will not work if you do not eat a cake. 
