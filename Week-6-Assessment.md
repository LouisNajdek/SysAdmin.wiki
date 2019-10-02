[Refer to Network Architecture if there is any confusion about the network itself](https://github.com/LouisNajdek/SysAdmin/wiki/Network-Architecture)

### Firewall basics (Also turn on workstation)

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






