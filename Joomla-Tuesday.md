**Joomla** can be built for Linux on z Systems running UBUNTU by following these instructions.  Version 3.4.3 has been successfully built & tested this way.
More information on Joomla is available at https://www.joomla.org and the source code can be downloaded from http://joomlacode.org

_**General Notes:**_

i)  When following the steps below, please use a standard permission user unless otherwise specified.

ii) This recipe uses vi as a standard command line editor but you are welcome to use any alternative line editor of your choice

iii) A directory `/<source_root>/` will be referred to in these instructions.  This is a temporary writeable directory anywhere you'd like to place it.

iv) For convenience  vi  has been used in the instructions below when editing files, replace with your desired editing program if required.

_v) Add following repos in `/etc/apt/sources.list` file and upgrade the system, if any of the mentioned package on Ubuntu is missing._  
```
deb http://ports.ubuntu.com/ubuntu-ports/ xenial main restricted universe multiverse  
deb-src http://ports.ubuntu.com/ubuntu-ports/ xenial main restricted universe multiverse  
deb http://ports.ubuntu.com/ubuntu-ports/ xenial-security main restricted universe multiverse  
deb http://ports.ubuntu.com/ubuntu-ports/ xenial-updates main restricted universe multiverse  
deb-src http://ports.ubuntu.com/ubuntu-ports/ xenial-security main restricted universe multiverse  
deb-src http://ports.ubuntu.com/ubuntu-ports/ xenial-updates main restricted universe multiverse
```


## Building Joomla

###Obtain pre-built dependencies and create `/<source_root>/` directory.

1. Use the following commands to obtain dependencies :

    For UBUNTU
    ```shell
    sudo apt-get update
    
    sudo apt-get install wget apache2 mysql-server php5 php5-mysql 
    ```
    	
### Start Apache and Mysql 

1. start Apache 
    ```shell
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
### Product Build -  Joomla 3.4.3

1. Extract Joomla source code 
    
  ```shell
  cd /var/www/html
  sudo mkdir Joomla
  cd Joomla
  sudo wget http://joomlacode.org/gf/download/frsrelease/20086/162539/Joomla_3.4.3-Stable-Full_Package.tar.gz
  sudo tar -zxvf Joomla_3.4.3-Stable-Full_Package.tar.gz
  ```
  
2. Install Joomla

    i) Restart the HTTP Server 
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
	

###References:  
http://php.net/manual/en/install.unix.apache2.php    
https://docs.joomla.org/J3.x:Installing_Joomla#cite_note-PHPFileHandler-3
