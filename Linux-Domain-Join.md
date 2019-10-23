You will need to have realmd installed to join a Windows active directory. 

The following command will install what is needed to do so.

`sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd`

After installation, the domain can be joined by typing 

`realm join --user=louis.najdek-adm@louis.local louis.local`

You can verify you are in by typing 'realm list'



