**Joomla** can be built for Linux on z Systems running UBUNTU by following these instructions.  Version 3.4.3 has been successfully built & tested this way.
More information on Joomla is available at https://www.joomla.org and the source code can be downloaded from http://joomlacode.org

_**General Notes:**_

i)  When following the steps below, please use a standard permission user unless otherwise specified.

ii) This recipe uses vi as a standard command line editor but you are welcome to use any alternative line editor of your choice

iii) A directory `/<source_root>/` will be referred to in these instructions.  This is a temporary writeable directory anywhere you'd like to place it.

## Building Joomla

###Obtain pre-built dependencies and create `/<source_root>/` directory.

1. Use the following commands to obtain dependencies :

    For UBUNTU
    ```shell
    sudo apt-get update
    
    sudo apt-get install wget  git tar make gcc autoconf python libxml2 libexpat1-dev libpcre3-dev g++ libncurses5-dev libncursesw5-dev bison zlib1g-dev libxml2-dev libpng-dev mysql-server apache2 apache2-dev libmysqld-dev vim mysql-client php5-cgi php5-cli php5-common php5-dbg php5-dev php5-json php5-readline php-mysql
    ```
    	
### Start Apache and Mysql 

1. start Apache 
    ```shell
    sudo /usr/sbin/apachectl configtest
  	sudo /usr/sbin/apachectl  -k start
    
	```

2. Start the DB if it is not started
	```shell
    sudo /usr/bin/mysqld_safe --user=mysql & 
    
	```
	
3.  Grant access to the mysql user
  ```shell
/usr/bin/mysql -u root -p
GRANT ALL PRIVILEGES ON *.* TO 'mysql'@'localhost'; 
exit
```

### Dependency Build -  php-5.6.2

1. Download the php source code, then extract it.
	
  ```shell
  cd /<source_root>/
  wget http://www.php.net/distributions/php-5.6.8.tar.gz 
  tar xvzf php-5.6.8.tar.gz && cd php-5.6.8
  cd php-5.6.8
  ``` 

2. Bootstrap to configure the Makefile. Then Make and Install the utility.   

  ```shell
  ./configure --prefix=/usr/local/php  --with-apxs2=/usr/bin/apxs --with-gd --with-zlib --enable-mbstring --with-config-file-path=/usr/local/php --with-mysql --
  make
  sudo make install
  ```
### Product Build -  Joomla 3.4.3

1. Extract Joomla source code 
    
  ```shell
  cd /var/www/html
  mkdir Joomla
  wget http://joomlacode.org/gf/download/frsrelease/20086/162539/Joomla_3.4.3-Stable-Full_Package.tar.gz
  sudo tar -zxvf Joomla_3.4.3-Stable-Full_Package.tar.gz
  ```
  
2. Install Joomla

    i) Start the HTTP Server (if not started)
    ```shell
    /usr/sbin/apachectl configtest
  	sudo /usr/sbin/apachectl  -k start
    ```
    ii) Start the MySQL Database (if not started)
    ```shell
    sudo /usr/bin/mysqld_safe --user=mysql &
    ```

    iii) Access the Joomla install file using a browser
	
    ```shell
  	http://<host-ip>:<port>/Joomla/installation/index.php
    ```
     	
    _**Note:** if you get an error like "Forbidden You don't 	have permission to access / on this server" you may need 	to update the permissions of the parent directory where 	you installed Apache HTTP Server, for example `sudo chmod 	o+x <user parent directory>`_

###_[Optional]_ Post installation Setup and Testing. 

1. To Manage the site content visit the index file at 

    ```shell
	 http://<host-ip>:<port>/Joomla/index.php
    ```

###_[Optional]_ Clean up.
1.    Remove the ` /<source_root>/` directory to tidy up.

    ```shell
    sudo rm -rf /<source_root>/
    sudo rm /<http_build_location>/htdocs/Joomla_3.4.3-Stable-Full_Package.tar.gz
    ```
 

	

###References:  
http://php.net/manual/en/install.unix.apache2.php    
https://docs.joomla.org/J3.x:Installing_Joomla#cite_note-PHPFileHandler-3
