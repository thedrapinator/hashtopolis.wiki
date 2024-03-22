## Intro:
This guide explains how to deploy the new version of hashtopolis which now uses docker, and enable encrypted communication between the users and the server, and between the server and the agents. It also has guidance on data migration as well as solving common issues during installation.

## Install Hashtopolis following the standard guide and edit the .env file with passwords of your choosing:
    MYSQL_ROOT_PASS=XXXXX
    MYSQL_DATABASE=hashtopolis
    MYSQL_USER=hashtopolis
    MYSQL_PASSWORD=XXXXX

    HASHTOPOLIS_ADMIN_USER=admin
    HASHTOPOLIS_ADMIN_PASSWORD=XXXXX    
    HASHTOPOLIS_DB_HOST=db    

    HASHTOPOLIS_APIV2_ENABLE=0    
    HASHTOPOLIS_BACKEND_URL=http://localhost:8080/api/v2    

Docker Compose Edits:
Next the docker compose file must be edited to only open ports to localhost (changes highlighted).

    version: '3.7'    

    services:    

      hashtopolis-backend:    

        container_name: hashtopolis-backend    

        image: hashtopolis/backend:latest    

        restart: always    

        volumes:    

          - [hashtopolis:/usr/local/share/hashtopolis:Z](http://hashtopolis/usr/local/share/hashtopolis:Z)    

        environment:    

          HASHTOPOLIS_DB_USER: $MYSQL_USER    

          HASHTOPOLIS_DB_PASS: $MYSQL_PASSWORD    

          HASHTOPOLIS_DB_HOST: $HASHTOPOLIS_DB_HOST    

          HASHTOPOLIS_DB_DATABASE: $MYSQL_DATABASE    

          HASHTOPOLIS_ADMIN_USER: $HASHTOPOLIS_ADMIN_USER    

          HASHTOPOLIS_ADMIN_PASSWORD: $HASHTOPOLIS_ADMIN_PASSWORD    

          HASHTOPOLIS_APIV2_ENABLE: $HASHTOPOLIS_APIV2_ENABLE    

        depends_on:    

          - db    

        ports:    

          - **127.0.0.1:8080**:80    

      db:    

        container_name: db    

        image: mysql:8.0    

        restart: always    

        volumes:    

          - [db:/var/lib/mysql](http://db/var/lib/mysql)    

        environment:    

          MYSQL_ROOT_PASSWORD: $MYSQL_ROOT_PASS    

          MYSQL_DATABASE: $MYSQL_DATABASE    

          MYSQL_USER: $MYSQL_USER    

          MYSQL_PASSWORD: $MYSQL_PASSWORD    

      hashtopolis-frontend:    

        container_name: hashtopolis-frontend    

        image: hashtopolis/frontend:latest    

        environment:    

          HASHTOPOLIS_BACKEND_URL: $HASHTOPOLIS_BACKEND_URL    

        restart: always    

        depends_on:     

          - hashtopolis-backend    

        ports:    

          - **127.0.0.1:4200**:80    

    volumes:    

      db:    

      hashtopolis:    

## Start Docker:

From same folder as docker compose file as the hashtopolis-server user:

    docker compose up -d    

Install nginx:
    sudo apt install nginx    

## Generate self signed certs for nginx SSL (optional):
Generate Self Signed Certs (only for testing):
    sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/hashtopolis.key -out /etc/ssl/certs/hashtopolis.crt    

## Generate dhparam file (takes a long time):
    sudo openssl dhparam -out /etc/nginx/dhparam.pem 4096    

## Update ssl-params.conf:
sudo nano /etc/nginx/snippets/ssl-params.conf

    ssl_protocols TLSv1.2;    
    ssl_prefer_server_ciphers on;    
    ssl_dhparam /etc/nginx/dhparam.pem;    

    #ssl_ciphers ECDHE-RSA-AES256-GCM-SHA512:DHE-RSA-AES256-GCM-SHA512:ECDHE-RSA-AES256-GCM-SHA384:DHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-SHA384;    

    ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-RSA-AES128-CBC-SHA:ECDHE-RSA-AES256-CBC-SHA:AES128-GCM-SHA256:AES256-GCM-SHA384:AES128-SHA256:AES256-SHA256:AES128-SHA:AES256-SHA;    

    ssl_ecdh_curve secp384r1; # Requires nginx >= 1.1.0    

    ssl_session_timeout  10m;    

    ssl_session_cache shared:SSL:10m;    

    ssl_session_tickets off; # Requires nginx >= 1.5.9    

    ssl_stapling on; # Requires nginx >= 1.3.7    

    ssl_stapling_verify on; # Requires nginx => 1.3.7    

    resolver 8.8.8.8 8.8.4.4 valid=300s;    

    resolver_timeout 5s;    

    # Disable strict transport security for now. You can uncomment the following    

    # line if you understand the implications.    

    # add_header Strict-Transport-Security "max-age=63072000; includeSubDomains; preload";    

    add_header X-Frame-Options DENY;    

    add_header X-Content-Type-Options nosniff;    

    add_header X-XSS-Protection "1; mode=block";    


## Update default config for nginx:

Note: uncomment for the cert being used (bold text)


    sudo nano /etc/nginx/sites-available/default    

    upstream htpbackend {    

        server localhost:8080;    

    }    

    upstream htpfrontend {    

        server localhost:4200;    

    }    

    server {    

            listen 443 ssl;    

            listen [::]:443 ssl;    

            server_name [example.com](http://example.com/):443;    

            #Size archive        client_max_body_size 50M;    



            access_log      /var/log/nginx/hashtopolis.access.log;    

       

            #ssl_trusted_certificate  /etc/letsencrypt/live/mydomain/chain.pem;    

            #ssl_certificate /etc/ssl/certs/hashtopolis.crt;    
            ssl_certificate /etc/ssl/certs/**domain.com.crt**;    
       

            #ssl_certificate_key /etc/ssl/private/hashtopolis.key;    
            ssl_certificate_key /etc/ssl/private/**domain.com.key**;    
       

            ssl_trusted_certificate /etc/ssl/certs/DigiCertCA.crt;    



            location / {    

                   proxy_set_header   X-Forwarded-For $remote_addr;    

                   proxy_set_header   Host $host;    

                   proxy_pass         http://htpbackend/;    

            }    

    }    

    server {    

        listen 80;    

        listen [::]:80;    

        server_name [example.com](http://example.com/);    

        return 302 https://$server_name$request_uri;    

    }    

    server {    

        listen 4201;    

        server_name [example.com](http://example.com/):4201;    

    location / {    

            proxy_pass http://htpfrontend/;    

            proxy_set_header Host $host;    

            proxy_set_header X-Real-IP $remote_addr;    

            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;    

            proxy_set_header X-Forwarded-Proto $scheme;    

        }    
    # Add additional configurations as needed    
    }    

## Nginx Check changes:
    sudo nginx -t    

output should show:

    nginx: [warn] "ssl_stapling" ignored, issuer certificate not found    
    nginx: the configuration file /etc/nginx/nginx.conf syntax is ok    
    nginx: configuration file /etc/nginx/nginx.conf test is successful    

## Nginx Apply changes:
    sudo systemctl restart nginx    

## Hashtopolis config:
Update url config settings in hashtopolis to https://<IP> or https://domain.com

## Configure AGENTS:
    ssh <server>    
    sudo su    
    pip3 install --upgrade certifi (if using pyenv need to use the python path from hashtopolis.service)    

nano /path/to/ca-certificates.crt
    To find correct crt file:

     /path/from/hashtopolis.service or hashopolis-agent.service python3
        >>> import certifi
        >>> certifi.where()

## Append certs to the file given by certifi:

    sudo systemctl stop hashtopolis.service    
    nano /etc/hosts    
    **<IP-Address> [domain.com](http://domain.com/)**    
    sudo su hashtopolis    
    cd ~    
    backup files    
    wget https://domain.com/agents.php?download=1 -O hashtopolis.zip --no-check-certificate    
    /path/to/python3 /opt/hashtopolis_agent/hashtopolis.zip --url https://domain.com/api/server.php --voucher XXXXX    
    ctrl+c    
    sudo systemctl start hashtopolis.service    

## Hashtopolis Config Changes:

Make a trusted agent in hashtopolis config for the new agent
Note: add flag --force to task to bypass errors if using a VM to test

## Data Migration and Import Export Tips:

Import Data Tips (may change depending of file structure):
Import data into /var/lib/docker/volumes/hashtopolis-server_hashtopolis/_data/import

## MYSQL Connect:
New Database:
docker exec -it db /bin/bash
mysql -p -Dhashtopolis

Login with root password from .env file

Old Database:
mysql -u root -Dhashtopolis -p password

MYSQL Queries:
select hash,plaintext from Hash where plaintext='password';
select hash,plaintext from Hash where IsCracked='1' into outfile '/var/lib/mysql-files/passwords-all.txt' columns terminated by ':';

## DOCKER SHELL TIPS:
sudo docker run -it --entrypoint /bin/bash hashtopolis/frontend:latest
sudo docker run -it --entrypoint /bin/bash hashtopolis/backend:latest
docker exec -it db /bin/bash

Root on a container Example:
sudo docker exec -u 0 -it 6299c3077c0e bash

## 500 Agent Cant Send Solve Error Due to Insufficient Memory Fix:
Get root on docker:
sudo docker exec -u 0 -it 6299c3077c0e bash
Create .htaccess file and increase memory:

root@[XXXXX:/var/www/html#](http://XXXXX/var/www/html) cat .htaccess 

php_value memory_limit 5G