[Refer to Network Architecture if there is any confusion about the network itself](https://github.com/LouisNajdek/SysAdmin/wiki/Network-Architecture)

### Firewall basics (Also turn on workstation and AD)

[Lab Link](https://docs.google.com/document/d/1-XcJ2gEjgBkTEluPB4NYKCjHchag2m1UZANIAqLSLMU/edit#)

**Change network adapter settings**

Network adapter 1: _SYS255-B-WAN_

Network adapter 2: _SYS255-B-LAN-louis.najdek_

Username: root

Password: Ch@mpl@1n!19

### Assign interfaces 

LAN change to em1

WAN change to em0 


### Set interface IP addresses
* Select WAN interface
* Do not use DHCP to configure the WAN IPv4 address
* Enter my address (10.0.17.149)
* 24 bit subnet mask
* WAN upstream gateway: 10.0.17.2 
* IPv4 name server: 10.0.17.2
* No IPv6, respond to to DHCP
* Press enter to bypass ipv6 config
* respond no to http for the gui
* _Select 1 for LAN interface_
* No DHCP
* LAN address is 10.0.5.2
* 24 bit subnet
* Do not have an upstream LAN gateway( This is the gateway for the LAN) Press enter.
* No DHCP
* Bypass IPv6 config
* Do not enable a LAN DHCP server
* Do not revert to HTTP

### Moving over to Windows Workstation...

Set windows workstation to LAN

[Add new admin user to WK01](https://docs.google.com/document/d/1mnjUIZ1UqK6Klw2ZKlOs8Gf7nMETFqud6lb-eIyD2HE/edit)

Configure IPv4 stuff (control panel)

![](https://lh3.googleusercontent.com/J8tI4aVLNJ4DmeZ6M9gAanSLnEozka35uBHJuZ8YkdwG4JOK0m-8AVAR7BnaJFBz-162AO1SO0ncUD4k0kPSdarZEo3RdFD_mChHwls5jQsHR4vr129DICtgej8XCHqwptXGMAGI)

Set computer name to wks01-louis

### Web GUI Config

_Go to htttps://10.0.5.2_

Same credentials- root/Ch@mpl@1n!19

Screens where default needs to be changed:

* System Wizard: General information
    * Hostname: fw1-louis
    * Domain: louis.local
* System Wizard: Configure WAN Interfact
    * RFC1918 Networks: Uncheck "block private networks from entering via WAN"
* System Wizard: Set root password (KEEP AS CURRENT ONE)

### Moving to ad01...

[Lab 2](https://docs.google.com/document/d/1p_SAaRlDF_noFukhFArUedUR1bblM1nifSaRPDSG1tY/edit)

Change network adapter in Vsphere 

Default startup EXCEPT FOR Product key (Click do this later) and set an administrator password(Ch@mplainSYS22!)

Server Manager should start instantly. Change IPv4 to the following

`IP Address:  10.0.5.5`
`Netmask: 255.255.255.0`
`Gateway 10.0.5.2 (Make sure fw01 is running).`
`DNS 10.0.5.2`
`Discoverable option.  If this dialog shows up, select`

![](https://lh6.googleusercontent.com/clfuLqaV_kZ9Awrr2fe8Sh5iYZaEud6aYXOhOA4AE_S7kgDgvgjnuSzz35DPwpkdy2i1_KmIt_Q_yFaFs13r8io-nr0044hh9QLN19H-puML4NbsS-kkPex15OJggXjvWA0jP0E)

Change computer name to: ad01-louis

_Reboot_

Try whoami and ping google.com in cmd to make sure things are working, as well as hostname

**Installing the ADDS Role**

Open server manager, click manage, add roles and features. [Refer to "Installing the ADDS Role for screenshots on what to change](https://docs.google.com/document/d/1p_SAaRlDF_noFukhFArUedUR1bblM1nifSaRPDSG1tY/edit#)

Choose the restart destination server option and select yes on the confirmation dialog.  

### Promotion 

Click notification flag on server managers, promote this server to a domain controller.

Select _Add a new forest_, make root domain name `louis.local` 

Enter a DSRM password: B1gF!gWasp

Ignore delegation for this DNS server error

NetBIOS domain name defaults to LOUIS(thats me)

![Make sure paths are right](https://lh3.googleusercontent.com/aGYDkKGHRqHRxsBbZyfq60wzwWbjizBUXoSFWC3ojLN4VXWimFpZpDh_FqPL39lxMskePKc8HfddJHEM1Q55Sv-GLwiBO3FlBaSyZ81C2-H0QkP47nYh7_1MWPpOfjKSE6562qjd)

Review and finalize

### While thats taking forever, this is a good time to setup DHCP

[DHCP Lab](https://docs.google.com/document/d/125Ow1J6dk_h_MnZB4vrpCgLh4LokoBaU-RCKISzvHsY/edit)

Open dhcp01, dont forget to set network adapter.

CentOS password: Ch@mpl@1n!19

[NMTui link](https://sites.google.com/a/champlain.edu/cncs-wiki/home/operating-systems/linux/network-configuration)  OR [Devin's video (on nmtui)](https://drive.google.com/file/d/159rkSPeDkNa1tEDCzLfifZNbSoiXVGUq/view)

**DHCP01 network settings in nmtui**

* IP Address and Netmask - 10.0.5.3/24
* Gateway - 10.0.5.2
* DNS - 10.0.5.5
* Search Domain - louis.local
* Hostname - dhcp01-louis

Hit ok then restart network using systemctl restart network

ifconfig shows that info is correct

Make new User (`useradd louis`) Make Password (`passwd louis`) Password- `b1gr3d123`

Give account sudo privledges: `usermod -aG wheel louis`

type 'nano /etc/dhcp/dhcpd.conf'

![](https://lh6.googleusercontent.com/DbPk6L9lzva2XKPgXVw_JUrNxryvjGSbq95px5_Uqix4wrrcqNlKwJDxBvGRZqYwFsO83MIV3-7e3S3QkT1tQXfyg8-Pg6-7rKcDhlYr8izTt45Bhu48Er1cq23v9ZC0G1zz_KY8)

Change the file to be the picture shown  above.

Start DHCP 'system ctl start dhcp'

Check status 'systemctl status dhcp'

Enable dhcp 'systemctl enable dhcpd'

'firewall-cmd --add-service=dhcp --permanent'

'firewall-cmd --reload'

### Check on AD
[Lab 2, from adding a DNS record onwards](https://docs.google.com/document/d/1p_SAaRlDF_noFukhFArUedUR1bblM1nifSaRPDSG1tY/edit#)
Adding a DNS record

From Server Manager context menu select DNS Manager

**Forward Lookup Zone**
* Find and expand the forward lookup zone for my domain name, right click, new host (A or AAAA)
* Fill out name `fw01-louis`, IP`10.0.5.2`, create PTR record (will not work)

**Reverse DNS**

In DNS manager right click reverse look up zones and make a new zone. Follow wizard defaults until Reverse Lookup Zone Name, make network id '10.0.5'

Go back to forward lookup zone fw01 properties and enable PTR record checking. Then CHECK AND RECHECK. Same for AD server. 

Make a forward lookup zone for the DHCP server and a reverse DNS.

**Create named domain users on ad01**

On AD DS on context menu, go to AD01 then right click for active directory users and computers. 

Add a new user under domains folder. User will be a domain admin with the new louis.najdek-adm. 

Admin password: `C00lP-word`

Add user to domain admins.

Create a non privileged account louis.najdek 

Password: 'L4meP-word'

### Use windows 10 admin account and join with DHCP

IPV4 properties, obtain an IP address automatically



new password for newuser- n3wman