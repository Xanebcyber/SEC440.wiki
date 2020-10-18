### Mediawiki setup

For this project I used u1 and u3 as two load balanced and redundant databases.
u1 has an IP of 10.0.5.21 and u3 has an IP of 10.0.5.23

The haproxy servers at 10.0.6.10 are configured to loadbalance the traffic between the two database backend servers.

On both of the database servers, run the following:
$ sudo apt-get install apache2 mysql-server php php-mysql libapache2-mod-php php-xml php-mbstring

$ cd /tmp/ && wget https://releases.wikimedia.org/mediawiki/1.35/mediawiki-1.35.0.tar.gz

$ tar -xvzf /tmp/mediawiki-*.tar.gz

$ sudo mkdir /var/lib/mediawiki

$ sudo mv mediawiki-*/* /var/www/html/mediawiki

$ sudo chown -R 755:www-data /var/www/html/

$ sudo mysql -u root -p


#Creates the user and grants the user the ability to interact with the database that was created.  

>CREATE DATABASE SEC440;

>CREATE USER 'mediawikiuser'@localhost' IDENTIFIED BY '-----------';

>GRANT ALL ON mediawiki.* TO 'mediawikiuser'@'localhost' IDENTIFIED BY '-----------';

>FLUSH PRIVILEGES;

>EXIT;

Next work on providing the proper configuration of the mediawiki.conf file.

$ sudo vi /etc/apache2/sites-available/mediawiki.conf

Add the following lines to the files:

ServerAdmin admin@example.com

DocumentRoot /var/www/html/mediawiki/

ServerName localhost


$ sudo a2ensite mediawiki.conf

$ sudo dissite 000-default.conf

$ systemctl restart apache2



### Creating the Master and Slave configuration