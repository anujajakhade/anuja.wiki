
### Building Hibernate

The instructions provided below specify the steps to build Hibernate-5.2.5 on Linux on the IBM z Systems for RHEL 6.8, RHEL 7.1/7.2/7.3, SLES 11-SP4, SLES 12/12-SP1/12-SP2 and Ubuntu 16.04/16.10.

_**General Notes:**_  
i) _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Install the Dependencies

   * RHEL 6.8
		
	With IBM SDK:
		
			
			  sudo yum install -y git wget 
			  
			
	 *  Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  

    	_**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable 


   * RHEL 7.1/7.2/7.3
		
	With IBM SDK:
		
			
			 sudo yum install -y git java-1.8.0-ibm java-1.8.0-ibm-devel
			
	With Open JDK:
		
			
			sudo yum install -y git  wget zip unzip  -y git java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x

	
   * SLES 11-SP4
		
	With IBM SDK:
		
			
			   sudo zypper update -y
               sudo zypper install -y git  wget 
			
		
	
    *  Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  

    	_**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._  
		  
  
   * SLES 12
		
	With IBM SDK:
		
			
			   sudo zypper update -y
               sudo zypper install -y git  wget 
			
		
	
    *  Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  

    	_**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._  
		
   * SLES12-SP1/12-SP2
		
	With IBM SDK:
		
			
			    sudo zypper update -y
                sudo zypper install -y git  java-1.8.0-ibm java-1.8.0-ibm-devel
			
	With Open JDK:
		
			
			    sudo zypper update -y
                sudo zypper install -y git  wget zip unzip  git java-1_8_0-openjdk java-1_8_0-openjdk-devel      
		
   * Ubuntu 16.04/16.10
	
	With IBM SDK:   

	
			sudo apt-get update
			sudo apt-get install -y git wget
			
      *  Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  

    	_**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._  

	With Open JDK:
	
			sudo apt-get update
			sudo apt-get install -y git openjdk-8-jdk
			
### Step 2: Set Environment Variables

  ```bash
     export JAVA_HOME=<path to java>
     export PATH=$JAVA_HOME:$PATH 
     export JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF8
     export _JAVA_OPTIONS=-Xmx10g
  ```
  

### Step 3: Build and install Hibernate
  * Get the source

     ```bash
	cd /<source_root>/
	git clone git://github.com/hibernate/hibernate-orm.git
    cd hibernate-orm
    git checkout 5.2.5
    ```
	
  * Change gradle/wrapper/gradle-wrapper.properties to include gradle 3.1 binary (FOR IVM SDK)

	  ```diff
        @@ -3,4 +3,4 @@ distributionBase=GRADLE_USER_HOME
        distributionPath=wrapper/dists
        zipStoreBase=GRADLE_USER_HOME
        zipStorePath=wrapper/dists
        -distributionUrl=https\://services.gradle.org/distributions/gradle-3.0-milestone-1-bin.zip
        +distributionUrl=https\://services.gradle.org/distributions/gradle-3.1-bin.zip
      ```
 
 
  * Create the required directory
    ```bash
		 mkdir -p $HOME/.gem/jruby/1.9
    ```

  * Build Hibernate  
    ```bash
		 ./gradlew build -x :documentation:renderGettingStartedGuides -x :documentation:renderIntegrationGuide -x :documentation:renderUserGuide -x test
    ```  
	
  * Run Testcases (Optional)
   
    With IBM SDK
    ```bash
        ./gradlew test -Dtests.haltonfailure=false --continue
    ```  
	
    With Open JDK
    ```bash
         ./gradlew test 
    ```
	
_**Note:** With IBM JDK, there are few test case failures which are also observed on Intel x86 VM when built using IBM JDK. These failures can be ignored._
  
  
### References  
https://github.com/hibernate/hibernate-orm/tree/5.2.5
