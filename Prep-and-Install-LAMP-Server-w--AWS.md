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

## Wordpress install on LAMP

* Download and unzip WordPress package
    * `wget https://wordpress.org/latest.tar.gz`
    * `tar -xzf latest.tar.gz`
* Start and login to WordPress install
    * `sudo systemctl start mariadb`
    * `mysql -u root -p`
_This portion is done inside the MySQL cmd prompt
* Create a username/password combo for MySQL database
    * `CREATE USER '<username>'@'localhost' IDENTIFIED BY '<password>';`
* Create MySQL Database and grant privileges
    * `CREATE DATABASE `<database name>`;`
    * `GRANT ALL PRIVILEGES ON `wordpress-db`.* TO "<username>"@"localhost";
    * `FLUSH PRIVILEGES;`
    * `exit`
* Create `wp-config.php`
    * `cp wordpress/wp-config-sample.php wordpress/wp-config.php`
    * `nano wordpress/wp-config.php` and replace the following:
        * `define('DB_NAME', '<database name>');
        * `define('DB_USER', '<username>');`
        * `define('DB_PASSWORD', '<password>');`
        * Replace the `KEY` and `SALT` values from a generated one on this link
            * https://api.wordpress.org/secret-key/1.1/salt/
* Install WP files to root
    * `cp -r wordpress/* /var/www/html/`
* Allow WordPress to use Permalinks
    * `sudo vim /etc/httpd/conf/httpd.conf`
        * Replace the `AllowOverride None` to `AllowOverride All` under the section `<Directory "/var/www/html">`
* Install PHP graphics
    * `sudo yum install php-gd`
    * To Verify: `sudo yum list installed | grep php`
* Fix file perms
    * `sudo chown -R apache /var/www`
    * `sudo chgrp -R apache /var/www`
    * `sudo chmod 2775 /var/www`
    * `find /var/www -type d -exec sudo chmod 2775 {} \;`
    * `find /var/www -type f -exec sudo chmod 0664 {} \;`

* Restart services and run WordPress install script
    * `sudo systemctl restart httpd`
    * `sudo systemctl enable httpd && sudo systemctl enable mariadb`
    * `sudo systemctl status mariadb`
        * If not running, run `sudo systemctl start mariadb`
    * `sudo systemctl status httpd`
        * If not running, run `sudo systemctl start httpd`
WordPress should be accessible on the AWS EC2 public DNS









