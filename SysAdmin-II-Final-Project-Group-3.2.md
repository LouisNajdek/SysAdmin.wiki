# [Link to RVTM](https://docs.google.com/spreadsheets/d/1Snk9OvwHzofBZHcQpEKULAewQo0Vfr1z6qk8aKnFKx8/edit?usp=sharing)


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
 ## Ansible setup for windows
`wget https://raw.githubusercontent.com/ansible/ansible/devel/examples/scripts/ConfigureRemotingForAnsible.ps1 -outfile ansible.ps1 ` then update the ansible controller's inventory.txt to add a [windows] and [windows:vars] section.

Add dc1 to server list

Created admin and nonadmin users for Louis

In DNS manager created forward and reverse lookup zones for dc1, mgmt1, and fw1.



louis.najdek and louis.najdek-adm, both have Ch@mpl@1n!20 password


# DHCP1
IPv4 Address: 172.16.1.10 \
Edit /etc/sysconfig/network-scripts/ifcfg-ens192 to change configurations, then use `hostnamectl set-hostname dhcp1` to change hostname. \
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
`Install-ADDSDomainController -DomainName "final.local" -Credential $(Get-Credential)` \
sign in as a domain admin account \
dc2 is now acting as a backup domain controller. on systems in the lan set primary dns to dc1 and secondary to dc2. 

# WS2
setup ws2 networking with dhcp
set hostname and join the domain

# dhcp2
configure network and change hostname.
`sudo yum install dhcpd` \
configure `/etc/dhcp/dhcpd.conf` so that it looks like [this](https://github.com/brian-anderson01/SYS-265-Tech-Journal/blob/master/dhcpd.conf) \
`systemctl enable dhcpd` \
`systemctl start dhcpd`

# Setting up ansible on dhcp1 and dhcp2
`useradd final` \
`passwd final` \
`usermod -aG wheel final` \
`vi /etc/sudoers.d/final` \
in the file input: `final ALL=(ALL) NOPASSWD: ALL` \


# mgmt2
`cd /etc/netplan` \
`vi 50-cloud-init.yaml` \
the file should look like this and then the networking is done \
`netplan apply` \
`hostnamectl set-hostname mgmt2` \
`sudo adduser final` \
`usermod -aG sudo final` \
`vi /etc/sudoers.d/final` \
in the file input: `final ALL=(ALL) NOPASSWD: ALL` \
final user can now elevate to root without password 

### Install and setup ansible mgmt2
`sudo apt-add-repository ppa:ansible/ansible` \
`sudo apt-get update` \
`sudo apt-get install sshpass ansible -y` \
`sudo apt-get install python-pip python-setuptools -y` \
`sudo pip install wheel pywinrm pywinrm[kerberos]` 

**Logged in as user final on mgmt2** run: `ssh-keygen -t rsa -C "deployer"` \
`ssh-copy-id -i ~/.ssh/id_rsa final@dhcp1` \
`ssh-copy-id -i ~/.ssh/id_rsa final@dhcp2`


# util

`yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python -y`

`realm join --user=administrator final.local`

updated /etc/sssd/sssd.conf so fqdn not required for user accounts 

`use_fully_qualified_names = False`

`fallback_homedir = /home/%u`

# Docker
Setup networking and change host name \
add an A record on dns manager for docker \
`sudo apt update` \
`sudo apt install apt-transport-https ca-certificates curl software-properties-common` \
`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -` \
`sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"` \
`sudo apt update` \
`apt-cache policy docker-ce` \
`sudo apt install docker-ce` \
`sudo systemctl status docker` \
`sudo apt install docker-compose`

`docker-compose -f stack.yml up` \
`sudo apt-get install rng-tools` \
`sudo systemctl enable rng-tools` \
`sudo systemctl start rng-tools`

`git clone https://github.com/passbolt/passbolt_docker` \
`cd passbolt_docker`

If you want to edit some of the settings for the install such as database names and passwords:
`cd /passbolt_docker/env` \
Edit `mysql.env` and `passbolt.env` to look something like these: \
[mysql.env](https://github.com/brian-anderson01/SYS-265-Tech-Journal/blob/master/docker01/mysql.env) \
[passbolt.env](https://github.com/brian-anderson01/SYS-265-Tech-Journal/blob/master/docker01/passbolt.env)

`docker-compose -f docker-compose.yml up` \
wait for the install to finish then on wks go to http://docker and it should bring you to passbolt.

# Group Policy

### Deploy a domain wide background
create a new GPO and name it \
In Group Policy Management Editor go to User Configuration -> Policies -> Administrative Templates -> Desktop, and then click Desktop. In the details pane, double-click Desktop Wallpaper \
click enabled on the left then choose a wallpaper from a path \
set the style to whatever you want \
make sure the GPO is enforced to everyone and it is set to enforced. \
now gpupdate and the background should be on all domain computers, you may need to logout and login or restart the system.

### Enable remote desktop between ws1 and ws2
open group policy \
create a new GPO and name it \
navigate to: Computer Configuration -> Policies -> Windows Settings -> Security Settings -> Windows Firewall with Advanced Security -> Windows Firewall with Advanced Security -> Inbound Rules and Create a New Rule \
for rule type select port \
set protocol to tcp on port 3389 \
click next \
choose allow connection \
uncheck public \
then name the rule \
now we need to enable remote desktop \
Go to Computer Configuration -> Policies -> Administrative Templates -> Windows Components -> Remote Desktop Services -> Remote Desktop Session Host -> Connections \
Set "Allow users to connect remotely by using Remote Desktop Services" to Enable.
Now go to Computer Configuration -> Policies -> Administrative Templates -> Windows Components -> Remote Desktop Services -> Remote Desktop Session Host -> Security \
Set Require user authentication for remote connections by using Network Level Authentication to Enable. \
Now remote desktop should be enabled. \
Make sure to enforce the GPO before testing.

### move W1 and W2 user profiles and home directories to a DFS share.
create a shared folder on dfs1 \
`cd C:\` \
`mkdir share` \
`NET SHARE sharename=c:\share  "/GRANT:Everyone,FULL"` \
Now mount the share to a network drive on mgmt1: \
Open group policy \
go into final.local \
create a new GPO and name it "shared drive from dfs1" \
right click and edit the gpo \
go to User Configuration -> Preferences -> Windows Settings -> Drive Maps
Right-click on Drive Maps and then click New -> Mapped Drive \
click the action drop down and choose create \
set the location as \\\dfs1.final.local\sharename \
label it as dfs1 share \
choose a drive letter or just let it choose itself \
check the reconnect box \
at the bottom choose "show this device" on the left and on the right choose "show all drives" \
now go to the common tab and check "run in logged-on user's..." \
now run gpupdate or reboot and the drive should show up 

on mgmt go to ad users and computers \
select the users who's home directories are being sent to dfs (ctrl click) \
right click and choose properties \
go to the profile tab \
check the home folder box and user profile box \
choose the drive letter that the share is on and for the location input: \\dfs1.final.local\sharename\%username%
do the same for the profile path

Now we need to move the document folder \
open group policy and create a new GPO and name it \
edit \
go to User Configuration-> Policies-> Windows Settings->Folder Redirection \
choose the document folder and right click and choose properties \
for settings choose basic \
for the root path choose the shared drive \
click ok \
now repeat for the desktop, pictures, music, videos, favorites, contacts, downloads folders \
now enforce the GPO and gpupdate. \
after one or two logins the folders should show up in the shared drive. \

### Creating Linux-Admins group on AD that can sudo to root
Create a new group in active directory named linux-admins \
add users to the group \
on util: \
`yum install sssd realmd oddjob oddjob-mkhomedir adcli samba-common samba-common-tools krb5-workstation openldap-clients policycoreutils-python` \
`vi /etc/sssd/sssd.conf` \
`vi /etc/sudoers.d/linux-admins` \
input the following line: \
`%linux-admins    ALL=(ALL)       ALL` \
save the file \
now any users that are part of the linux-admins group that login to util can elevate to root and run sudo commands.

