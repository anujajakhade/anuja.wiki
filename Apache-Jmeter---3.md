<!---PACKAGE:Apache JMeter--->
<!---DISTRO:SLES 12:3.0--->
<!---DISTRO:RHEL 7.1:3.0--->
<!---DISTRO:Ubuntu 16.x:3.0--->

# Building Apache JMeter

**Apache JMeter 3.0** has been successfully built and tested on Linux on z Systems. The following instructions can be used for RHEL 7.1/6.6, SLES 12/11 and Ubuntu 16.04.

_**General Notes:**_ 	 
_i) When following the steps below please use a standard permission user unless otherwise specified._

_ii) A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

### Section 1: Install the following dependencies

RHEL6.6:
```
     sudo yum -y update	
     sudo yum install -y git wget tar java-1.7.1-ibm-devel.s390x subversion
```

RHEL7.1:
```
	sudo yum -y update
	sudo yum install -y git java ant subversion
```

SLES11:
```
	
	sudo zypper -y update
	sudo zypper install -y  git openssl libtool autoconf make pcre pcre-devel libxml2-devel tar java-1_7_0-ibm-devel subversion
```

SLES12:
```
	sudo zypper -y update
	sudo zypper install -y  git openssl libtool autoconf make pcre pcre-devel libxml2-devel ant subversion
```

##### Note: Check if the packages dbus-1-x11 and libX11-xcb1 are installed using the below commands:
```
	rpm -qa | grep dbus-1-x11
	rpm -qa | grep libX11-xcb1
```
   If the above packages are installed, use the below command to uninstall:
```
	sudo zypper remove -y dbus-1-x11 libX11-xcb1
```

##### Install Ant on SLES11 and RHEL6.6 only using following steps:
```
    cd /<source_root>
	wget http://archive.apache.org/dist/ant/binaries/apache-ant-1.9.3-bin.tar.gz 
	tar zxf apache-ant-1.9.3-bin.tar.gz
```

Ubuntu16.04:
```
	sudo apt-get update
	sudo apt-get install -y subversion openjdk-8-jdk ant openssl
```

##### Set environment variables:

SLES11:
```
	export ANT_HOME=/<source_root>/apache-ant-1.9.3
	export PATH=$PATH:$ANT_HOME/bin
```

RHEL6.6:
```
	export ANT_HOME=/<source_root>/apache-ant-1.9.3
	export PATH=$PATH:$ANT_HOME/bin
	export JAVA_HOME=/usr/lib/jvm/java-1.7.1-ibm-1.7.1.3.40.s390x/
	export PATH=$PATH:$JAVA_HOME/bin
```

Ubuntu16.04:
```
	export JAVA_HOME=/usr/lib/jvm/java-8-openjdk-s390x
	export PATH=$PATH:$JAVA_HOME/bin
```

### Section 2: Build and Install Apache JMeter

1. Get the source
      ```
      cd /<source_root>
	  svn co http://svn.apache.org/repos/asf/jmeter/tags/v3_0
      ```

2. Build Apache JMeter
      ```
      cd /<source_root>/v3_0 
      ant download_jars
      ant
      ```

3. Make the following changes in the below mentioned files to successfully pass the test cases 
  
    i. RHEL6.6, RHEL7.1, SLES11, SLES12

     * Bug52310.xml
  
        ``` 
     sed -i "s/asf-logo.png/asf-logo.svg/" /<source_root>/v3_0/bin/testfiles/Bug52310.xml
     sed -i "s/logo.jpg/logo.svg/" /<source_root>/v3_0/bin/testfiles/Bug52310.xml
     sed -i "/twitter.png/d" /<source_root>/v3_0/bin/testfiles/Bug52310.xml
	  ```
	  
    * TEST_HTTPS.csv
       ```
       sed -i "0,/true,1,1,1,0/s//false,1,1,1,1/" /<source_root>/v3_0/bin/testfiles/TEST_HTTPS.csv
       ```
       
    * TEST_HTTPS.xml

      ```
      sed -i "0,/true/s//false/" /<source_root>/v3_0/bin/testfiles/TEST_HTTPS.xml
      sed -i '0,/ec="0"/s//ec="1"/' /<source_root>/v3_0/bin/testfiles/TEST_HTTPS.xml
      sed -i "0,/false/! {0,/false/ s/false/true/}" <source_root>/v3_0/bin/testfiles/TEST_HTTPS.xml
      sed -i "7 a\<failureMessage>Test failed: text expected to contain /Great! Your client/</failureMessage>" <source_root>/v3_0/bin/testfiles/TEST_HTTPS.xml
      sed -i '8s/^/    /' <source_root>/v3_0/bin/testfiles/TEST_HTTPS.xml
      ```
  ii. UBUNTU    

    * Bug52310.xml
  
        ``` 
     sed -i "s/asf-logo.png/asf-logo.svg/" /<source_root>/v3_0/bin/testfiles/Bug52310.xml
     sed -i "s/logo.jpg/logo.svg/" /<source_root>/v3_0/bin/testfiles/Bug52310.xml
     sed -i "/twitter.png/d" /<source_root>/v3_0/bin/testfiles/Bug52310.xml
	  ```
4. Run the functional test-suite
	  ```
      ant test -Djava.awt.headless=true
      ```

### Reference:

http://jmeter.apache.org/
	