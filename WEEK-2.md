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
