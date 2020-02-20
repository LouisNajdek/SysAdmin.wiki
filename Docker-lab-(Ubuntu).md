CREATING USER IS ADD USER AS OPPOSED TO USER ADD
Adding a user to the sudo group - `sudo usermod -aG sudo _username_`

## Netplan

The /etc/netplan YAML file has to be configured to the following specifications

` network: `

   `ethernets:`

     ` _adapter_: ` 
         
     ` addresses: `

     `- ip address/prefix`

    ` dhcp: false`



     `gateway4: _ip address_`

    ` nameservers:`

        `addresses:`

       ` - _ip address_`
## Changing hostname

Hostname change is a multi-step process. First, you need to change it on the command line using `hostnamectl set-hostname _hostname_ `

Next, open the /etc/hosts file and change the hostname there. then open the cloud.cfg file and set ` preserve_hostname: ` to ` false `.

##Docker installation : https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-18-04
   
### Allow port: 

` sudo ufw allow _port_ `

## Commands

` -d: Detached mode, docker will run in the background `

` -P: Publish all `

`docker stop $(docker ps -a -q) ` 

`docker system prune -a`

`docker volume prune`