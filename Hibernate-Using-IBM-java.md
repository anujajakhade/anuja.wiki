# Building Hibernate

Hibernate 5.2.5 can be built and tested on Linux on z Systems for  RHEL6.8, RHEL.1/7.2/7.3, SLES11-SP4 and SLES12/SP-1/SP2 by following these instructions.

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


### Step 1: Install the dependencies 
 * RHEL 6.8
	
			sudo yum update
			sudo sudo yum install -y git wget zip unzip

     *  Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  

    	_**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly

 * RHEL 7.1/7.2/7.3

                  sudo yum update
                  sudo yum install -y git wget zip unzip java-1.8.0-ibm java-1.8.0-ibm-devel

    *  Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  

    	_**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._
    
 * SLES11-SP4
	
              sudo zypper update -y
              sudo zypper install -y git wget zip unzip

    *  Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  

    	_**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._  

	
* SLES12/12-SP1/12-SP2

   * For SLES12 
           
              sudo zypper update -y
              sudo zypper install -y git wget zip unzip 


     *  Download IBM Java 8 sdk binary from [IBM Java 8] (SLES12 only)(http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  

    	_**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._  

   *  For SLES12-SP1/SLES12-SP2 

             sudo zypper update -y
             sudo zypper install -y git wget zip unzip java-1.8.0-ibm java-1.8.0-ibm-devel
                      
* Ubuntu 16.04/16.10
	
			sudo apt-get update
			sudo apt-get install -y git wget gradle

	 *   Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  

    	_**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._

* Install gradle using the steps below (for RHEL/SLES)
 
  ```bash
           cd /<source_root>/
           wget https://services.gradle.org/distributions/gradle-3.2.1-bin.zip
           unzip gradle-3.2.1-bin.zip
           export PATH=/<source_root>/gradle-3.2.1/bin:$PATH
   ```

### Step 2: Set environmental variables
   ```
        export JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF8
        export _JAVA_OPTIONS=-Xmx10g
   ```

### Step 3: Build and install Hibernate
 *  Get the source
     ```
        cd /<source_root>/
        git clone git://github.com/hibernate/hibernate-orm.git
        cd hibernate-orm
        git checkout 5.2.5
     ```
     
 *  Create the required directory 
    ```
        mkdir -p <$HOME>/.gem/jruby/1.9
    ```

*  Build Hibernate 
    
       ```
        gradle build -x :documentation:renderGettingStartedGuides -x :documentation:renderIntegrationGuide -x :documentation:renderUserGuide -x test

       ```
*  Run test cases(Optional)  
    

       ```bash
        gradle test -Dtests.haltonfailure=false

       ```

_**Note:** With IBM JDK, there are few test case failures which are also observed on Intel x86 VM when built using IBM JDK. These failures can be ignored._ 

 
###Reference:
https://github.com/hibernate/hibernate-orm/tree/5.2.5
