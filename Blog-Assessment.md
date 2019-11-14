CentOS configuration (IF YOU NEED TO UNINSTALL PHP TYPE `yum uninstall php*`)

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

Setting up wordpress: https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-on-centos-7

`mysql -u root -p`

`CREATE DATABASE wordpress;`

`CREATE USER wordpressuser@localhost IDENTIFIED by 'password';`

`GRANT ALL PRIVILEGES ON wordpress.* TO wordpressuser@localhost IDENTIFIED by 'password';`

`FLUSH PRIVILEGES;`

`exit`

`sudo yum install php-gd`

`sudo service httpd restart`

`cd ~`

`sudo yum install wget`

`yum install rsync`

`wget httpd://wordpress.org/latest.tar.gz`

`tar xzvf latest.tar.gz`

`rsync -avP ~/wordpress/ /var/www/html/`

`mkdir /var/www/html/wp-content/uploads`

`sudo chown -R apache:apache /var/www/html/*`

`cd /var/www/html`

`cp wp-config-sample.php wp-config.php`

`vi wp-config.php`

shift + c, change defaults to 

> define('DB_NAME', 'wordpress');

> /** MySQL database username */
define('DB_USER', 'wordpressuser');

> /** MySQL database password */
define('DB_PASSWORD', 'password');"

complete through web interface, save passwords




