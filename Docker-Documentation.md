##Configurations 

These configurations will be done on your server containing docker.

Create a directory for your container, in this case being /yourl/. 

Once in the directory, perform the following command.

`vi docker-compose.yaml`


This is an example configuration. You will need to alter the environment variables to fit your network.

***



version: '3.1'

services:

  mysql:

    image: mariadb:latest

    restart: unless-stopped

    environment:

      MYSQL_ROOT_PASSWORD: l4me_p4ssword

      MYSQL_DATABASE: yourls

      MYSQL_USER: biglou

      MYSQL_PASSWORD: l4me_p4ssword

    networks:

      - big-network


  yourls:

    image: yourls

    restart: always

    ports:

      - 80:80

    environment:

      YOURLS_DB_PASS: l4me_p4ssword

      YOURLS_USER: biglou

      YOURLS_PASS: l4me_p4ssword

      YOURLS_DB_HOST: mysql

      YOURLS_DB_USER: root

      YOURLS_DB_NAME: yourls

      YOURLS_SITE: http://docker01-louis.louis.local

    depends_on: 

      - mysql

    networks:

      - big-network  
    
networks:

  big-network:

    driver: bridge



***

Run the yaml file with ` docker-compose up -d `, and wait a minute or so. 

## Web client configuration

Switch over to an internet browser, and enter the url you set as the variable ` YOURLS_SITE `, followed by /admin/. In my case, it was http://docker01-louis.louis.local/admin/

It will bring you to a screen where you can press a button reading "install yourls". Press it, and then it will notify you regarding the creation of data tables and an update to a config file. There will be a button reading "YOURLS Administration page". Clicking that will bring you to a login page, where you will use the credentials set in the docker-compose.yaml 

## Shorten URLS

You can now shorten URLS by entering the URL and the desired shortened URL name!