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
