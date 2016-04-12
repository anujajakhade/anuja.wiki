###Building Apache Http Web Server

The **Apache HTTP** web server can be built for Linux on z Systems running RHEL 7.1/6.6 or SLES 12/11 by following these instructions. Version 2.4.18 has been successfully built & tested this way.

**General Notes:**

i) When following the steps below please use a standard permission user unless otherwise specified.

ii) A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it

iii) Where the instructions refer to 'vi' you may, of course, use an editor of your choice

#Building Apache HTTP Web Server

1. Install build dependencies

	For RHEL 7.1 & 6.6

		sudo yum install git openssl openssl-devel gcc libtool autoconf make pcre pcre-devel libxml2 libxml2-devel expat-devel which wget tar

	And for SLES 12 & 11

		sudo zypper install git openssl openssl-devel gcc libtool autoconf make pcre pcre-devel libxml2 libxml2-devel libexpat-devel wget tar

2. SLES 11 & RHEL 6.6 **Only** - build libtool

	SLES 11 and RHEL 6.6 have too old a version of libtool available for Apache HTTP Server to build successfully so you need to build a later version

	i.  Download libtool source code

		cd /<source_root>/
		wget http://ftpmirror.gnu.org/libtool/libtool-2.4.6.tar.gz
		tar -xvf libtool-2.4.6.tar.gz
		cd libtool-2.4.6

	ii. Configure and make

		./configure
		make

	iii.Install libtool

		sudo make install

3.  Extract Apache HTTP source code (and supporting packages)

		cd /<source_root>/
		#wget http://mirror.fibergrid.in/apache//httpd/httpd-2.4.18.tar.gz
        #tar -xzvf httpd-2.4.18.tar.gz
		git clone https://github.com/apache/httpd.git
		cd httpd
		git checkout 2.4.18
		cd /srclib
		git clone https://github.com/apache/apr.git

4.  Build Apache Portable Runtime

		cd apr
		./buildconf 
		./configure
		make
		sudo make install

5.  Build HTTPD

		cd /<source_root>/httpd
		./buildconf
		./configure --prefix=<build-location>

    _**Note:** For SLES 11, Change line no. 220 in file /\<source_root>/httpd-2.4.18/modules/ssl/ssl_engine_io.c as follows:  
	   Replace `need_flush = !SSL_is_init_finished(outctx->filter_ctx->pssl)` with `need_flush = !SSL_is_init_finished(outctx->filter_ctx->pssl);`_  

		make

    _**Note:** Skipping the `--prefix` results in Apache httpd being installed in the default location._

6.  Install

		sudo make install

7.  Verification

    _**Note:** All the following commands may require `sudo` depending on the `<build-location>` specified_

    Update your configuration as necessary

		vi <build-location>/conf/httpd.conf

    Verify the configuration and start the server

		<build-location>/bin/apachectl configtest
		<build-location>/bin/apachectl -k start
    
	_**Note:** If `<build-location>` is the prefix you specified, ensure that in <build-location>/conf/httpd.conf file,_
	_values for `User` and `Group` fields are same as that of `<build-location>`. Else, it will display forbidden(403) error in the browser._  
    
	Test the webserver

		<build-location>/bin/apachectl -k stop

    _**Note:** `<build-location>` is the prefix you specified on step 5 - if you didn't specify a prefix it should be installed to `/usr/local/apache2`_

#References:
https://github.com/apache/httpd