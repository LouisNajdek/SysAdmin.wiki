Using sconfig, set the following:

* Hostname = fs01-louis
* domain = louis.local
* ip = 10.0.5.8 (Static don't use DHCP)
* netmask = 255.255.255.0
* gateway = 10.0.5.2
* dns = 10.0.5.6

##On Ad...

In add features
![](https://lh4.googleusercontent.com/Bitc0AYy2CX5v30svaq4yCEEZovbTGadNgnEZb_16QGYgM2BknHc_NhBynUpt4uaEwfw7izJT_mRB1827XLNtMx-1qa7HQxmzjlFGElwxyunpi05SugJiwOxXnTTDql4AqMo8r4Q)

Then on All Servers, add servers->fs01-louis.

## In active directory

I made an OU called SYS-255, with the OU's in it computers, users, groups. Made the group Sales-Users, and the users Alice (added to sales) and bob.

## Back on server manager

In all servers for fs01 added features, ![](https://lh6.googleusercontent.com/LfI-gBoPA39auOISzdvbfj1yXdKn1eMJp4-2JZ1gJ6j3gkG-Qrb1CMX1vb94B3K2811xV431Pb6pGBrYmLc_L0NIfHslvJ2C1TnyOHatVYYVn55ReuEvgY02RvsL9OeNkT_HDEW7)

On fs01 did the command `netsh advfirewall firewall set rule group=”Remote File Server Resource Manager Management” new enable=yes`

On AD02 connect to fs01 using file server resource manager to test the command.

On the shares tab of file and storage services,  made a new share. SMB Quick share, chose the fs01 server and left the other settings alone. 

Local path: C:\Shares\Sales

Remote Path: \\fs01-louis\Sales

for permissions, assigned the sales users group with full permissions, removed the everyone group.