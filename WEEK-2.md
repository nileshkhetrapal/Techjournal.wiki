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
