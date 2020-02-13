# nmcli 

Nmcli is used to control the network  manager from the command line. Changing the IP done by performing the following command.

`nmcli con mod ens192 ipv4 address 10.0.5.x`

You can update/activate the adapter with `con up ens192`

# Cockpit

Cockpit is a web based tool for managing servers. It is a centOS 8 default, however you will need to install the dashboard to manage multiple servers. This can be done via `yum install cockpit-dashboard`.

You'll need to perform the following commands to enable cockpit and allow it to be used on the network.

` sudo systemctl enable --now cockpit.socket `
` sudo firewall-cmd --add-service=cockpit --permanent `

Don't forget to reload the firewall. 

Cockpit can be accessed through the server url on port 9090, typed out in a browser as ` https://_serverip or hostname_:9090/ `

To add a server to cockpit after installing dashboard, click on the plus sign in the servers tab of the dashboard page.


