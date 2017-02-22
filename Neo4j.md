<!---PACKAGE:Neo4j--->
<!---DISTRO:SLES 12.1:2.3--->
<!---DISTRO:RHEL 7.2:2.3--->
<!---DISTRO:Ubuntu 16.x:2.3--->

# Building Neo4j

The instructions provided below specify the steps to build Neo4j version 3.1.0 on IBM z Systems for following distributions:

*         RHEL (6.8, 7.1, 7.2, 7.3)     
*         SLES (11 SP4, 12, 12 SP1, 12 SP2)     
*         Ubuntu (16.04, 16.10)     


_**General Notes:**_ 	 
* When following the steps below, please use a standard permission user unless otherwise specified.

* A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it.

1.  Install the Build Dependencies    
    
	RHEL 6.8
	
	```
     sudo yum install git gcc-c++ make wget tar graphviz rpm git unzip bzip2

     ```
	
	RHEL (7.1, 7.2, 7.3)

     ```
     sudo yum install git gcc-c++ make wget tar graphviz maven rpm git unzip bzip2

     ```

    SLES 11 SP4
	
	```
	 sudo zypper install git gcc-c++ make graphviz rpm wget tar unzip bzip2 awk
	 
	 ```
	
	SLES (12, 12 SP1, 12 SP2)

	 ```
	 sudo zypper install git gcc-c++ make graphviz rpm wget tar unzip bzip2
	 
	 ```
		 
    Ubuntu (16.04, 16.10)
	 
	 ```
	 sudo apt-get install git gcc g++ make graphviz rpm wget maven tar unzip bzip2 npm nodejs nodejs-legacy devscripts debhelper rpm openjdk-8-jdk-headless
	 ```
			
	Install IBM Java 8 
	    
	Neo4j requires Java SDK 8 Service Pack 21 or higher in order to avoid illegal CRC32 checksum error in test cases. 
	Download the Java SDK 8 Installable package for Linux on z Systems 64-bit from [here](https://developer.ibm.com/javasdk/downloads/#tab_sdk8) and use the command below to install java  
		
	```
			chmod +x ibm-java-s390x-sdk-8.0-3.21.bin
			sudo ./ibm-java-s390x-sdk-8.0-3.21.bin	
			export JAVA_HOME=<path_to_java_installation_directory>
			export PATH=$JAVA_HOME/bin:$PATH
	```

2.  Download and Install Node.js for RHEL (6.8, 7.1, 7.2, 7.3) and SLES (11 SP4, 12, 12 SP1, 12 SP2)
	
	Download the IBM Node.js SDK for Linux on System z 64-bit binary from [here](https://developer.ibm.com/node/sdk/#v4) and follow the instructions provided [here](http://www.ibm.com/support/knowledgecenter/SSWLKB_4.0.0/com.ibm.javascript.4.doc/ia_install.html) to install Node.js

	
3.  Install necessary npm modules for SLES (11 SP4, 12, 12 SP1, 12 SP2)
	 ```
	 npm install -g grunt-cli 
	 ```
	 
4.  Download maven binary executable for RHEL 6.8 and SLES (11 SP4, 12, 12 SP1,12 SP2)
 
	 ```
	 cd /<source_root>/
	 wget https://archive.apache.org/dist/maven/maven-3/3.0.5/binaries/apache-maven-3.0.5-bin.tar.gz
	 tar -zxvf apache-maven-3.0.5-bin.tar.gz
	 export PATH=/<source_root>/apache-maven-3.0.5/bin:$PATH
	 ```
	
5.  Set Environment variables
 
	RHEL (6.8, 7.1, 7.2, 7.3) and SLES (11 SP4, 12, 12 SP1, 12 SP2)
    ```
    export MAVEN_OPTS="-Xmx1024m"
	```
	
	Ubuntu (16.04, 16.10)
	```
    export MAVEN_OPTS="-Xmx1024m -XX:MaxPermSize=512m"
	export JVM_ARGS="-Xms1024m -Xmx1024m"
	```

6.  Download Neo4j source code 	
	 ```
	 cd /<source_root>/
	 wget https://github.com/neo4j/neo4j/archive/3.1.0.zip 
	 unzip 3.1.0.zip
	 cd /<source_root>/neo4j-3.1.0
     ```	 

7.	Build the source 
    
    7.1. To build individual jar files and execute test cases run the following command
     ```
     mvn clean install -DskipBrowser -fn 
     ```
     To build without running test cases execute the following
	 ```
	 mvn clean install -DskipBrowser -DskipTests -fn 
	 ```
	_**Note:**The build may fail due to problem related to line endings.In such cases use `-Dlicense.skip=true` as command line argument._
    
	7.2. To build the standalone tarball 
	```
	cd /<source_root>/neo4j-3.1.0/packaging/standalone
	mvn clean install -DskipBrowser -DskipTests
	```
	_**Note:**Above step creates tarballs in /`<source_root>`/neo4j-3.1.0/packaging/standalone/target/ folder.We will extract the `neo4j-community-3.1.0-SNAPSHOT-unix.tar.gz` tarball._
	
8. Running Neo4j	
	
	```
	cd /<source_root>/neo4j-3.1.0/packaging/standalone/target
	cp neo4j-community-3.1.0-SNAPSHOT-unix.tar.gz /<source_root>/
	cd /<source_root>/
	tar zxvf neo4j-community-3.1.0-SNAPSHOT-unix.tar.gz
	cd neo4j-community-3.1.0-SNAPSHOT
	bin/neo4j console
	```

9. **Additional Notes**
	
	* If build fails due to the error "Too many open files" try increasing the limit for number of open files.	
		```
		ulimit -n 4096
		```
	
	* Some of the test cases might fail due to time-out. In such a case you will have to increase the timeout and re-run the test case.	 
		For example	 
		```
		At Line 465 change SEMI_LONG_TIMEOUT_MILLIS to LONG_TIMEOUT_MILLIS in file /<source_root>/neo4j-3.1.0/community/io/src/test/java/org/neo4j/io/pagecache/PageCacheTest.java
		At Line 533 change SHORT_TIMEOUT_MILLIS to LONG_TIMEOUT_MILLIS in file /<source_root>/neo4j-3.1.0/community/io/src/test/java/org/neo4j/io/pagecache/PageCacheTest.java
		```
	
	* The testcase /`<source_root>`/neo4j-3.1.0/community/kernel/src/test/java/org/neo4j/qa/tooling/DumpProcessInformationTest.java is expected to fail for Neo4j built using IBM JDK since `jps` is not provided by IBM JDK.
	
	**NOTE:** *After building Neo4j it will be running on `localhost:7474`.*