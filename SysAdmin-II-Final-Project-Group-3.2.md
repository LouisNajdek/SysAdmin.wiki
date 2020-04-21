# Firewall 1
FW1 WAN IPv4 Address: 10.0.17.32

FW1 LAN: 172.16.1.2 

pfsense GUI admin password: Ch@mpl@1n!20
# DC1

Password: Ch@mpl@1n!20

`sconfig`

Name: dc1

IPv4 Address: 172.16.1.12

Install ADDS with Powershell with the following command:

`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools`

Install the domain forest with the following command

`Install-ADDSForest -DomainName final.local`

Domain is created with the name "final.local"

# MGMT 1

Administrator Password: Ch@mpl@1n!20
IPv4 Address: 172.16.1.14

Install Remote Server Administration Tools

Add dc1 to server list

Created admin and nonadmin users for Louis

In DNS manager created forward and reverse lookup zones for dc1, mgmt1, and fw1.



louis.najdek and louis.najdek-adm, both have Ch@mpl@1n!20 password


# DHCP1

IPv4 Address: 172.16.1.10


Edit /etc/sysconfig/network-scripts/ifcfg-ens192 to change configurations, then use `hostnamectl set-hostname dhcp1` to change hostname.

`sudo yum install dhcp`

# Workstation 1

Currently joined with static IP 172.16.1.20, is domain joined.

# DFS1

IPv4 Address: 172.16.1.22

# util

IPv4 Address: 172.16.1.15

# DC2
### Setup as backup domain controller

password: Ch@mpl@1n!20 \
ipv4 address: 172.16.1.21 \

Install ADDS with Powershell: \
`Install-WindowsFeature AD-Domain-Services -IncludeManagementTools` \
Now, set the dns server as dc1, 172.16.1.12 

Within powershell: \
`Install-ADDSDomainController -DomainName "final.local" -Credential $(Get-Credential)`
sign in as a domain admin account

# WS2
setup ws2 networking with dhcp
set hostname and join the domain

# dhcp2
configure network and change hostname.
`sudo yum install dhcpd` \
configure `/etc/dhcp/dhcpd.conf` so that it gives ips in a certain range for the network \
`systemctl enable dhcpd` \
`systemctl start dhcpd`

# mgmt2
setup network and change hostname

# util

`yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python -y`

`realm join --user=administrator final.local`

updated /etc/sssd/sssd.conf so fqdn not required for user accounts 

`use_fully_qualified_names = False`

`fallback_homedir = /home/%u`