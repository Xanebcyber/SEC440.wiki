For this project I used u1 and u3 as two load balanced and redundant databases.
u1 has an IP of 10.0.5.21 and u3 has an IP of 10.0.5.23

The haproxy servers at 10.0.6.10 are configured to loadbalance the traffic between the 

sudo apt-get install apache2 mysql-server php php-mysql libapache2-mod-php php-xml php-mbstring