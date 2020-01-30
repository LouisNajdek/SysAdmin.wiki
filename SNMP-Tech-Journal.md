SNMP, Simple Network Management Protocol, is a protocol which is used to view information on your systems. It allows for _proactive_ resource management on your network.

SETUP:

Linux installation `sudo yum install net-snmp-utils` (Installation occurs on all systems you want to be able to manage)

On the web server, the default snmp configuration file has to be changed. A backup copy and new blank file was made with `/etc/snmp/snmpd.conf` and the file was modified to reflect the following: 

`com2sec myNetwork 10.0.5.0/24 SYS 265`

`group myROGroup v2c myNetwork`

`view all included .1 80`

`access myROGroup "" any noauth exact all none none`

Windows Installation: Install using Server Manager

Allow remote computer management (using powershell on target system): `Set-NetFirewallRule -Displaygroup "Remote Event Log Management: -Enabled True`