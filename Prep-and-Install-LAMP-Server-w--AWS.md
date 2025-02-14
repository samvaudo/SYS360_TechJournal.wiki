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

