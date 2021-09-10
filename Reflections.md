## Week 2
* Chrome remote desktop
* ping scan, fping scan and nmap scan
* wireshark data capture
* https://pureinfotech.com/enable-remote-desktop-powershell-windows-10/ for remote desktop using powershell
* Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0
* Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
*rdp port is 3389
* change to high performance mode
* powercfg -list
* powercfg /setactive (guid of high performance setting)
* enter
*-sV flag for more information.
*-A flag for more information on the services running on that port
