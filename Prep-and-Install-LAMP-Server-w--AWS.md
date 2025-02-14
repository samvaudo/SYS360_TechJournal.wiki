## How to prep and install a LAMP Server in AWS

* Check for updates
    * `sudo yum update -y`
* Install lamp-mariadb and php
    * `sudo amazon-linux-extras install -y lamp-mariadb10.2-php7.2 php7.2`
* Install mariadb server
    * `sudo yum install -y httpd mariadb-server`
* Start, enable, and confirm enabling httpd
    * `sudo systemctl start httpd`
    * `sudo systemctl enable httpd`
    * `sudo systemctl is-enabled httpd`
* Enable file perms on `/var/www`
    * `sudo usermod -a -G apache ec2-user`
    * `groups` (Check for apache)
    * `sudo chown -R ec2-user:apache /var/www`
    * `sudo chmod 2775 /var/www && find /var/www -type d -exec sudo chmod 2775 {} \;`
    * `find /var/www -type f -exec sudo chmod 0664 {} \;`

## Putting PHP and Testing LAMP Server
* Display php info on .php file in `/var/www/html`
    * `echo "<?php phpinfo(); ?>" > /var/www/html/phpinfo.php`

## Secure MariaDB Server
* Setup MariaDB
    * `sudo systemctl start mariadb`
    * `sudo mysql_secure_installation`
        * When prompted, theres no root password, and set up a password, and set everything else to `Y`
    * `sudo systemctl enable mariadb`

## Install phpMyAdmin

* Dependency install and Service restart
    * `sudo yum install php-mbstring -y`
    * `sudo systemctl restart httpd`
    * `sudo systemctl restart php-fpm`

* When in `/var/www/html`, Download, create a folder for, and remove unnecessary files from phpMyAdmin
    * `wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz`
    * `mkdir phpMyAdmin && tar -xvzf phpMyAdmin-latest-all-languages.tar.gz -C phpMyAdmin --strip-components 1`
    * `rm phpMyAdmin-latest-all-languages.tar.gz`



