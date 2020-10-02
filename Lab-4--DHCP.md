The point of this lab is to install DHCP services on a Cent OS machine.
# Installing and configuration DHCP
Step 1- Install Putty. You will have to do it on the server. Disable the IE enhanced security configuration by going into the server manager, local server and selecting it from the menu.
Step 2- SSH using putty into the centos machine. Click [here](https://github.com/nileshkhetrapal/Techjournal/wiki/Lab-3---setting-up-a-centos-machine#ssh-session) to know how to SSH into a machine. 
Step 3- install DHCP by sudo yum install DHCP. press y in the end. 
enter sudo -i mode for editing files, otherwise it wont let you.
Step 4- Type vi /etc/dhcp/dhcpd.conf . This is where you can edit the dhcp configuration.
Use a to start typing in vi. Then press cntrl c to enter commands. Enter the :wq command to exit while saving your work. 
Step 5- subnet 10.0.5.0 netmask 255.255.255.0 {
option routers 10.0.5.2;
option subnet-mask 255.255.255.0;
option domain-name "nilesh.local";
option domain-name-servers 10.0.5.5;
range 10.0.5.100 10.0.5.150;
}
Step 6- systemctl restart dhcpd
# Starting DHCP services
Step 1- systemctl start dhcpd 
Step 2- systemctl status dhcpd
# Enable the service to start at boot
Step 1- systemctl enable dhcpd
it's really that simple.
# Configuring the Firewall to allow incoming DHCP requests
Step 1- firewall-cmd --list-all to see all the firewall stuff. 
Step 2- firewall-cmd --add-service=dhcp --permanent
Step 3- firewall-cmd --reload
Repeat step 1 to check again. 
# Windows 10 DHCP client
Just change the IPv4 property to take IP address automatically.
# Other DHCP stuff
There is a Release, Discover, Offer, Request, and ACK. Release means that the user is sending a request to the DHCP server to release their current IP Address and cancel the lease. Discover is used when the user discovers the DHCP server. The offer packet is the DHCP server offering the user an IP Address in the network. The request packet is used when the user accepts the IP Address and asks for the DHCP server to give it the address. ACK is when the server acknowledges the request.