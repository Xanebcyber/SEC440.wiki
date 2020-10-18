Begin by creating an amazon web service ubuntu 20.04 environment

When the system is booted up, run the following commands:
$ sudo apt update
$ sudo apt install apache2 php libapache2-mod-php mariadb-server mariadb-client php-mysql
$ sudo mysql_secure_installation

Do all of the options as yes, except for the disallow root sign on. If you agree to this you need to restart the system from the beginning

Continue to enter the following commands:

$ sudo a2enmod ssl
$ sudo service apache2 restart
$ sudo mkdir -p /etc/apache2/ssl
$ sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/apache2/ssl/server.key -out /etc/apache2/ssl/server.crt
When the config questions pop up from the command, enter the following:

Country Name (2 letter code) [AU]:US
State or Province Name (full name) [Some-State]:Vermont
Locality Name (eg, city) []:Burlington
Organization Name (eg, company) [Internet Widgits Pty Ltd]:SEC440
Organizational Unit Name (eg, section) []:
Common Name (e.g. server FQDN or YOUR name) []:https://ec2-34-201-39-129.compute-1.amazonaws.com
Email Address []:

$sudo vi /etc/apache2/sites-available/default-ssl.conf
Modify the following fields to match their configuration


ServerName mydomain.com:443
SSLEngine on
SSLCertificateFile /etc/apache2/ssl/server.crt
SSLCertificateKeyFile /etc/apache2/ssl/server.key


When that is entered save and exit the file. And begin entering commands again

$ sudo a2ensite default-ssl.conf
$ sudo service apache2 restart
$ sudo apt-get install mysql-server mysql-client
$ sudo service mysql start
$ sudo mysql -u root -p

> CREATE DATABASE wordpress_db;
> CREATE USER wordpressuser@localhost IDENTIFIED BY '-----------';
> GRANT ALL ON wordpressdb.* TO wordpressuser@localhost;
> EXIT

$ cd /tmp && wget http://wordpress.org/latest.zip
$ sudo apt install unzip
$ unzip latest.zip
$ sudo cp -rf wordpress/* /var/www/html/
$ sudo chown -R www-data:www-data /var/www/html/
$ sudo chmod -R 755 /var/www/html/
$ sudo cp /var/www/html/wp-config-sample.php /var/www/html/wp-config.php
$ sudo vi /var/www/html/wp-config.php
Modify the following fields to match

define(‘DB_NAME’, ‘wordpress_db‘);
define(‘DB_USER’, ‘wordpressuser‘);
define(‘DB_PASSWORD’, ‘-----------‘);

save and exit the files and begin entering commands. 
$sudo service apache2 restart


Now wordpress is set up and you can continue to set that up as normal. Once that is done, navigate to the Plugins panel on the left side of the screen. 
Find the button that says install plugins and click it.
From there, install the miniorange SSO plugin that allows for single sign on using a federated identity source. When that is installed, enable the plugin and click on it's tab on the left side of the screen to go to the configuration menu.

In the configuration menu, add the service you wish to authenticate with. Finally, navigate to the developer version on the site and copy the Client ID and the Secret key to the miniorange console. Additionally, copy the URI to the service page to where it asks for the URI. Save all of the configurations and you are all set to continue using your site. 


