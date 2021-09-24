## Active recon
* ping scan 10.0.5.2 - 50 report
 for ip in `seq 2 50` ; do
(ping -c 1 10.0.5.$ip | grep "64 bytes" | cut -d " " -f 4 | tr -d “:” &) >> sweep.txt ; done
* fping scan-
fping -g -a -q 10.0.5.2 10.0.5.50 >> sweep2.txt
* nmap scan -
for ip in `seq 2 50` ; do
(nmap -sn 1 10.0.5.$ip | grep "1 host up" | cut -d " " -f 4 | tr -d “:” &) >> sweep.txt ; done

* super important to run nmap as sudo 

##Port scanning
* sudo nmap -sn (ip) -p (port no.)
*Enable rdp on windows 10
*Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
*Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
*Install remmina on kali
* sudo apt-add-repository ppa:remmina-ppa-team/remmina-next
* sudo apt update
* sudo apt install remmina remmina-plugin-rdp remmina-plugin-secret
*Once that is done, open remmina and enter the credentials along with server IPs.
*use -A to get more details from nmap
* to scan more than one port at once : nmap 10.0.17.96 -p 1-6000
* -sT
The TCP Connect Port scan lets you detect open TCP ports. This scan method allows for a more granular approach to detecting open ports. A pentester might want to start with a TCP scan, and then move onto a UDP scan afterward.
*-p
If you want to specify a port, or a range of ports then this is the flag for you. You might have a specific port in mind, so targeting it specifically is more efficient and saves a lot of time.

*-p-
If time is on your side, and you need to be thorough, then this flag scans all of the ports on a system. It may take a while depending on a few factors such as network speed and the total number of ports that are open.
## Lab 2.1
* bash -c "echo >/dev/tcp/10.0.5.20/80" #this code will check if tcp port 80 is open 10.0.5.20
*cat mytargets.txt
10.0.5.20
10.0.5.22

*cat mytcpports.txt
22
80
443
8080
139
445
3389
110
119
123
145
135
389
989
990
161
*cat portscanner.sh
#! /bin/bash 
#made by Devin Paden; shamelessly copied by Nilesh Khetrapal 
hostfile=$(cat $1 | grep -E '([0-9]{1,3}\.){2}[0-9]{1,3}') 
portfile=$(cat $2 | grep -E q0-91{1,4}') 
echo "host,port" 
for host in $hostfile; do 
for port in $portfile; do 
timeout .1 bash -c "echo >/dev/tcp/$host/$port" 2> dev null 
echo "$host,$port" 
done 
done 

*Bash is the most overpowered tool in Linux. CMV. /dev is a directory that contains entries for the physical devices that may or may not be present in the computer. One of these is TCP. When Bash accesses this entry, with an IP and Port, it tries to establish a connection. 

*sudo nmap 10.0.5.22 #this will run the nmap scan against the IP, we will be able to see which ports are up and running on that computer.
*sudo nmap 10.0.5.22 -p 3389 #this will run the nmap scan only for tcp port number 3389
*
##install github on the kali machine. 
For whatever reason kali's browser refuses to work so I was not able to upload the .sh files