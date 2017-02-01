<!---PACKAGE:Couchbase--->
<!---DISTRO:SLES 12.x:4.1.0--->
<!---DISTRO:RHEL 7.x:4.1.0--->
<!---DISTRO:Ubuntu 16.x:4.1.0--->

# Building Couchbase

Couchbase 4.1.0 can be built and tested on IBM z Systems (RHEL 6.8, RHEL 7.1/7.2/7.3, SLES 12/12-SP1 and Ubuntu 16.04/16.10) by following these instructions.

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

#### Step 1 : Install the Dependencies

*	RHEL 6.8 
 
		sudo yum install wget tar git gcc-c++ make curl openssl-devel libcurl-devel snappy-devel ncurses-devel openssl unixODBC unixODBC-devel cmake  libevent  libtool bunzip2 svn autoconf

*	RHEL 7.1/7.2/7.3
     
		sudo yum install wget tar git gcc-c++ make curl openssl-devel libevent-devel libcurl-devel snappy-devel java-1.7.1-ibm java-1.7.1-ibm-devel ncurses-devel openssl unixODBC unixODBC-devel cmake svn autoconf

    
*	SLES 12/12-SP1

        sudo zypper install cmake wget tar git gcc-c++ make curl libopenssl-devel java-1.7.1-ibm-devel libevent-devel libcurl-devel snappy-devel ncurses-devel openssl unixODBC unixODBC-devel python-xml  svn autoconf

*   Ubuntu 16.04/16.10

		sudo apt-get install wget tar git g++ make curl libssl-dev libevent-dev libcurl4-openssl-dev libicu-dev libsnappy-dev ncurses-dev openssl libiodbc2-dev cmake svn autoconf


	Install java using the below link **(Ubuntu 16.04/16.10 Only)**
    
	Download the Java SDK 8 Installable package for Linux on z Systems 64-bit from [here](https://developer.ibm.com/javasdk/downloads/#tab_sdk8) and use the command below to install java  
		
		chmod +x ibm-java-s390x-sdk-8.0-3.20.bin
		sudo ./ibm-java-s390x-sdk-8.0-3.20.bin	
		export JAVA_HOME=<path_to_java_installation_directory>
		export PATH=$JAVA_HOME/bin:$PATH

		
**Other dependencies**

  *	To install Go, please refer to the [Go](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7) recipe

  *   To install Erlang 17.4, follow the steps given below:
   
      ```
	  wget http://www.erlang.org/download/otp_src_17.4.tar.gz
	  tar zxvf otp_src_17.4.tar.gz
	  cd /<source_root>/otp_src_17.4
	  export ERL_TOP=`pwd`
	  ./configure --prefix=/usr
	  make
	  sudo make install
      ```	  
  * To install CMake 3.5, follow the steps given below:
   
      ```
      wget https://cmake.org/files/v3.5/cmake-3.5.2.tar.gz && \
      tar xzf cmake-3.5.2.tar.gz && \
      cd cmake-3.5.2 && \
      ./configure --prefix=/opt/cmake && \
      make && \
      sudo make install && \
      export PATH=$PATH:/opt/cmake/bin 
      ```
    
  *   To install V8 libraries, follow the steps given below:
   
    ```
	repo_url="https://github.com/ibmruntimes/v8z.git"
    repo_branch="4.5-s390"
    git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git depot_tools
    export PATH=`pwd`/depot_tools:"$PATH"
    gclient config --spec "solutions = [{ \
    'name': 'v8', \
    'url': '$repo_url@$repo_branch' \
    }]"
    client gclient sync
    cd v8
    make -j4 s390x GYPFLAGS="-Dv8_use_external_startup_data=0" library=shared i18nsupport=off
    make -j4 s390x GYPFLAGS="-Dv8_use_external_startup_data=0 -Dcomponent=shared_library"  i18nsupport=off
	sudo cp -vR include/* /usr/include/
	sudo chmod 644 /usr/include/libplatform/libplatform.h
	sudo chmod 644 /usr/include/v8*h
	sudo cp -v out/s390x.release/lib.target/lib*.so /usr/local/lib64/ 
	sudo chmod -f 755 /usr/local/lib64/libv8.so
	sudo cp -v out/s390x.release/obj.target/tools/gyp/lib*.a /usr/local/lib64/

	```
  * To install ICU, follow the steps given below:
  
    ```
	svn export http://source.icu-project.org/repos/icu/tags/release-54-1/ icu
    cd <source>/icu/icu4c/source
    ./configure --enable-static --prefix=/usr && make && sudo make install
    Comment all libicu* files in /usr/local/lib64 so that Couchbase build can use newly built libraries from /usr/lib dir

	```
	
  * Install Flatbuffers
    
	```
	git clone https://github.com/google/flatbuffers
    cd flatbuffers
    Add the following line before #if !defined(FLATBUFFERS_LITTLEENDIAN)  in file include/flatbuffers/flatbuffers.h
    #define FLATBUFFERS_LITTLEENDIAN 0
	cmake -G "Unix Makefiles"
    make
    export PATH=$PATH:`pwd` 
	sudo make install
    ```


  * For RHEL 6.8, install following additional dependencies:

    * **gcc**(4.8.2)

      ```
      wget http://ftp.gnu.org/gnu/gcc/gcc-4.8.2/gcc-4.8.2.tar.bz2
      bunzip2  gcc-4.8.2.tar.bz2
      tar xvf gcc-4.8.2.tar
      cd gcc-4.8.2
      ./contrib/download_prerequisites
      mkdir build
      cd build/
      ../configure --disable-multilib --disable-checking --enable-languages=c,c++ --enable-multiarch --enable-shared --enable-threads=posix --without-included-gettext --with-system-zlib --prefix=/opt/gcc4.8
      make && sudo make install
      export PATH=/opt/gcc4.8/bin:$PATH
      export LD_LIBRARY_PATH=/opt/gcc4.8/lib64/:$LD_LIBRARY_PATH  
      sudo sh -c "echo '/opt/gccgo/lib64' >> /etc/ld.so.conf.d/gccgo.conf"  
      sudo /sbin/ldconfig  
      gcc --version
      ```

    * **git**(2.0.0)

      ```
      sudo yum install -y curl-devel expat-devel gettext-devel openssl-devel perl-devel zlib-devel  
      wget https://www.kernel.org/pub/software/scm/git/git-2.0.0.tar.gz  
      tar xvzf git-2.0.0.tar.gz  
      cd git-2.0.0  
      ./configure --prefix=/usr && make && sudo make install  
      git --version  
      ```

    * **libevent**(2.0.22)

      ```
      git clone https://github.com/libevent/libevent.git
      cd libevent/
      git checkout release-2.0.22-stable
      ACLOCAL="aclocal -I /usr/share/aclocal" autoreconf -if
      ./autogen.sh && ./configure && make && sudo make install
      ```

    * **Python**(2.7.12)
      * Please refer [this](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x) recipe to build Python 2.7.12
      * Couchbase 4.1.0 has a dependency on Python 2.7.12:  
      ```
        sudo mv /usr/bin/python /usr/bin/python_old
        sudo ln -s <python-2.7.12-build-location>/bin/python /usr/bin/  
        python -V  
      ```    
      _**Note:** ```python -V``` should show ```2.7.12```._

#### Step 2 : Update configuration to use gcc-6 and g++-6 **(Ubuntu 16.10 Only)**    
     
	  sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-6 40
	  sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-6 40
	  sudo update-alternatives --config gcc
	  sudo update-alternatives --config g++
	  export PATH=$PATH:/usr/local/go/bin
		
#### Step 3 : Download the Repo tool

*   Download the Repo tool using cURL tool and ensure that it has execute permissions
        
		cd /<source_root>/
		curl https://storage.googleapis.com/git-repo-downloads/repo > repo
		chmod a+x repo
		
            
#### Step 4 : Build, install and test Couchbase

*	Create a directory couchbase

		mkdir -p /<source_root>/couchbase

		
*	Clone the Couchbase 4.1.0 release using the the manifest file via Repo tool with the init and sync commands
		
		cd /<source_root>/couchbase
		git config --global user.email your@email.addr
		git config --global user.name  your_name
		../repo init -u git://github.com/couchbase/manifest -m released/4.5.0.xml
        ../repo sync

		
*   Edit the following files
    
1. `/<source_root>/couchbase/tlm/cmake/Modules/CouchbaseDefinitions.cmake`
	
    	Add the following line in the file
	
			ADD_DEFINITIONS(-DWORDS_BIGENDIAN=1)
	
2. `/<source_root>/couchbase/forestdb/src/arch.h`
	
		In section  `#elif __linux__`  add following lines		
        
	         #if defined(__s390x__)
             	#undef SPIN_INITIALIZER
             	#define SPIN_INITIALIZER (spin_t)(0)
             #endif
			 
		after line
		
			#define SPIN_INITIALIZER (spin_t)(1)
			             
3. `/<source_root>/couchbase/couchstore/src/views/bin/couch_view_file_merger.c`
    
    	Replace line ``}merge_file_type_t;``  with  ``};typedef unsigned char merge_file_type_t;``
	
 
*   Run the make command and start the building procedure

		cd /<source_root>/couchbase/
		make
		
		
*   Run the test cases using ctest tool

    ```
	cd /<source_root>/couchbase/build/
	ctest
    ```    


#### Step 5 : Start the server
			
*	Use the below command to start Couchbase Server

		/<source_root>/couchbase/install/bin/couchbase-server -- -noinput &
		
		
	We can view the  Couchbase UI at   http://localhost:8092


##### References:
http://www.couchbase.com/nosql-databases/couchbase-server
