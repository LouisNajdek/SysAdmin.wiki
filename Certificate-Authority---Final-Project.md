CA Password - b1gr3d123!

Had to use sysprep to change the SID of the machine.

Joined to the domain and changed the name of the server to CA1-louis

Installed Certificate Authority, and configured.

Common name for this CA: louis-CA1-LOUIS-CA

Distinguished name suffix: DC=louis,DC= local

I set the validity period to 1 month.

Certificate database location is C:\Windows\system32\CertLog

https://docs.microsoft.com/en-us/windows-server/networking/core-network-guide/cncg/server-certs/create-an-alias-cname-record-in-dns-for-web1

Trouble shooting: Had to change login from local admin to domain admin, 