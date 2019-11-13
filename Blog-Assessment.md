CentOS configuration

`useradd louis`

`passwd louis`

`usermod -aG group louis`

Configure nmtui

`nmtui`

`systemctl restart network`

Secure SSH: https://github.com/LouisNajdek/SysAdmin/wiki/Secure-SSH

Add A record for blog to DNS

Join to domain

https://github.com/LouisNajdek/SysAdmin/wiki/Linux-Domain-Join

Install httpd

`yum -y install httpd`

firewall: https://github.com/LouisNajdek/SysAdmin/wiki/Apache

`firewall-cmd --permanent --zone=public --add-service http`

`firewall-cmd --permanent --zone=public --add-service https`

`firewall-cmd --reload`

`firewall-cmd --list-all | grep services`

Run httpd

`systemctl start httpd && systemctl enable httpd && systemctl status httpd`

https://github.com/LouisNajdek/SysAdmin/wiki/LAMP-for-blog-assessment LAMP



