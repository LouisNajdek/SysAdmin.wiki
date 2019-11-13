Linux: you already have on CentOS

Apache: httpd yum installation

Mysql: https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-centos-7

`sudo yum install mariadb-server mariadb`

`sudo systemctl start mariadb`

`sudo mysql_secure_installation`

make password "password" then just hit enter for everything else

'sudo systemctl enable mariadb.service'

Php: Correct PHP version https://www.rosehosting.com/blog/how-to-install-php-7-2-on-centos-7/ , heres the commands

`yum update`

`yum install https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm`

`yum install yum-utils`

`yum install http://rpms.remirepo.net/enterprise/remi-release-7.rpm`

`yum-config-manager --enable remi-php72`

Now to install php

`sudo yum install php php-mysql`

`sudo systemctl restart httpd.service`

`sudo vi /var/www/html/info.php`

write the following to that file `<?php phpinfo(); ?>`



