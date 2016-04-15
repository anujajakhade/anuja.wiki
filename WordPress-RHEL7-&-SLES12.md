### Building WordPress

WordPress version 4.5 has been tested for Linux on z Systems. The following instructions can be used for RHEL 7.1/6.6 and SLES 12/11.

_**General Notes:**_ 	 
_When following the steps below please use a standard permission user unless otherwise specified._
	

### Section 1: Install dependencies

1.  Apache (with PHP enabled)

    * RHEL7.1:
	```
		sudo yum install -y httpd php* --skip-broken git mysql mariadb mariadb-server
	```
	* SLES12
	 ```
		sudo zypper install -y apache2 apache2-devel tar wget git-core mariadb gcc libtool autoconf make pcre pcre-devel libxml2 libxml2-devel libexpat-devel
	   ```
	
	Edit configuration file /etc/httpd/conf/httpd.conf and make the following changes.
	
	1. Replace  /var/www/html by /var/www/html/WordPress
	
	2. Add the server name at the end of the configuration file.
	  ```
		  ServerName localhost
	  ```	
		
	3.Enable the php module by adding the below lines at the end of the configuration file.
	
	  ```
		  AddType application/x-httpd-php .php
		  <Directory />
		  DirectoryIndex index.php 
		  </Directory>
	  ```
	4.Comment the below line   (FOR SLES12)
      /Include/etc/apache2/sysconfig.d/include.conf 
	 
	5.Build and install php (FOR SLES12)
     wget http://www.php.net/distributions/php-5.6.8.tar.gz
     tar xvzf php-5.6.8.tar.gz && cd php-5.6.8
     ./configure --prefix=/usr/local/php --with-apxs2=/usr/sbin/apxs2 --with-config-file-path=/usr/local/php --with-mysql
     make 
     sudo make install 	  
	  		
	6.Enable php module  (FOR SLES 12)
	    
	Add the following lines in the  /etc/apache2/httpd.conf file
	  ```
		AddType application/x-httpd-php .php
        
		<Directory /> 
		DirectoryIndex index.php 
		</Directory>
		
		LoadModule php5_module /usr/lib64/apache2/libphp5.so
	  ``` 

### Section 2: Download WordPress source code and configure

1.   Download and install WordPress

	RHEL7:
	  ```
	    cd /var/www/html
	    sudo git clone -b 4.5 https://github.com/WordPress/WordPress.git
	    cd WordPress
	  ```
	SLES12:
	  ```	
	  cd /srv/www/htdocs
	  sudo git clone -b 4.5 https://github.com/WordPress/WordPress.git
	  cd WordPress
      ``` 
2. Copy wp-config-sample.php into wp-config.php 
   
      ```
	  sudo mv wp-config-sample.php wp-config.php 
	  ```
3.	Make the following changes in the /etc/apache2/default-server.conf file
     
	  ```
	  /var/www/html by /var/www/html/WordPress  (For RHEL7)
	  /srv/www/htdocs by /srv/www/htdocs/WordPress  (For SLES12)
	  ```
	  
3.	Make the following changes in the wp-config.php file
	  ```
	1.Change the localhost to 127.0.0.1
	2.Change database_name_here to WORDPRESS
    3.Change username_here to Wordpress
    4.Change password_here to password
	  ```  
4.Initialize database server
	 ```
	  sudo /usr/bin/mysql_install_db --user=mysql
	 ```
5.Create database and Grant privileges to root user	
  ```
    sudo /usr/bin/mysqld_safe --user=mysql &
    /usr/bin/mysql  -e "GRANT ALL PRIVILEGES ON *.* TO 'root'@'%' IDENTIFIED BY 'password' with GRANT OPTION"  
    /usr/bin/mysql -e "create database WORDPRESS" && /usr/bin/mysql -e "create user 'Wordpress'@'localhost' identified by 'password'" 
    /usr/bin/mysql -e "grant all privileges on WORDPRESS.* to 'Wordpress'@'localhost' identified by 'password' with GRANT OPTION"
  ```
  
6. Start htttpd and mariadb server
    ```
     sudo /usr/sbin/httpd -D BACKGROUND
    ```
7. After starting WordPress, direct your Web browser to the WordPress Admin Console at: http://localhost:<port exposed>
  ### References:

     https://github.com/WordPress/WordPress.git/
ZN)VTZ8PQxMwTT7awA