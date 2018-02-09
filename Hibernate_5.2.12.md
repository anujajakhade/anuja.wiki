### Building Hibernate

The instructions provided below specify the steps to build Hibernate 5.2.12 on the Linux on IBM Z for the following distributions:

* RHEL (6.9, 7.1, 7.2, 7.3, 7.4)
* SLES (11 SP4, 12, 12 SP1, 12 SP2, 12 SP3)
* Ubuntu (16.04, 17.04, 17.10)


_**General Notes:**_  
*  _When following the steps below please use a standard permission user unless otherwise specified._

*  _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._

### Step 1: Install the Dependencies

* RHEL 6.9
		
    With IBM SDK:
			
        sudo yum install -y git wget tar awk boost-devel.s390x  boost.s390x

    * Download and install IBM Java 8 from [here](https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/8.0.4.11/linux/s390x/)
				     	
* RHEL (7.1, 7.2, 7.3, 7.4)
		
    With IBM SDK:

        sudo yum install -y git wget tar awk boost-locale.s390x glibc-common
    
    * Download and install IBM Java 8 from [here](https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/8.0.4.11/linux/s390x/)
			
    With Open JDK:
		
        sudo yum install -y git java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x boost-locale.s390x glibc-common

* SLES 11 SP4
		
    With IBM SDK:
		
        sudo zypper install -y git wget boost-devel gcc-locale glibc-locale libicu-devel tar awk
			
    * Download and install IBM Java 8 from [here](https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/8.0.4.11/linux/s390x/)  

* SLES 12
		
    With IBM SDK:
		
        sudo zypper install -y git wget libicu-devel libboost_locale1_54_0 perl-Encode-Locale gcc-locale glibc-locale tar awk
			
    * Download and install IBM Java 8 from [here](https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/8.0.4.11/linux/s390x/)
   			
* SLES (12 SP1, 12 SP2, 12 SP3)
		
    With IBM SDK:
		
        sudo zypper install -y git libicu-devel libboost_locale1_54_0 perl-Encode-Locale gcc-locale glibc-locale wget awk tar
	
    * Download and install IBM Java 8 from [here](https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/8.0.4.11/linux/s390x/)		
    
    With Open JDK:
		 
        sudo zypper install -y git java-1_8_0-openjdk java-1_8_0-openjdk-devel libicu-devel libboost_locale1_54_0 perl-Encode-Locale  gcc-locale glibc-locale    
		
* Ubuntu (16.04, 17.04)
	
    With IBM SDK:   

        sudo apt-get update
        sudo apt-get install -y git wget liblocales-perl libghc-old-locale-dev locales-all libboost-locale-dev locales
			
    *  Download and install IBM Java 8 from [here](https://public.dhe.ibm.com/ibmdl/export/pub/systems/cloud/runtimes/java/8.0.4.11/linux/s390x/)  

    	
    With Open JDK:
	
        sudo apt-get update
        sudo apt-get install -y git openjdk-8-jdk wget liblocales-perl libghc-old-locale-dev locales-all libboost-locale-dev locales
			
### Step 2: Set Environment Variables

  ```bash
     export JAVA_HOME=/<path to java>/
     export PATH=$JAVA_HOME/bin:$PATH 
     export JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF8     
     export _JAVA_OPTIONS=-Xmx10g                      # (for Open JDK)
     export LANG=en_US.UTF-8
  ```
  

### Step 3: Build and install Hibernate
  * Get the source

     ```bash
        cd /<source_root>/
        git clone git://github.com/hibernate/hibernate-orm.git
        cd hibernate-orm
        git checkout 5.2.12
    ```

  * Build Hibernate  
    ```bash
	 mkdir -p $HOME/.gem/jruby/1.9
    ```

      * With Open JDK
     ```bash
     ./gradlew build -x :documentation:renderGettingStartedGuides -x :documentation:renderIntegrationGuide -x :documentation:renderUserGuide -x test     
     ```
     * With IBM SDK   
     ```bash         
      ./gradlew build -x :documentation:renderGettingStartedGuides -x :documentation:renderIntegrationGuide -x :documentation:renderUserGuide -x findbugsMain -x findbugsTest -x test   
    ```  
	
### Step 4: Run Testcases (Optional)
   
   ```bash
     ./gradlew test -Dtests.haltonfailure=false --continue
   ```  

_**Note:** If  `hibernate-core:test` module  fails due to memory issues, edit the `build.gradle` file as below_

```diff
@@ -251,10 +251,10 @@ subprojects { subProject ->
 		task.jvmArgs += [
 				'-XX:+HeapDumpOnOutOfMemoryError',
 				"-XX:HeapDumpPath=${project.file( "${project.buildDir}/OOM-dump.hprof" ).absolutePath}",
-				'-XX:MetaspaceSize=512M'
+				'-XX:MetaspaceSize=1024M'
 		]
 
-		task.maxHeapSize = '2G'
+		task.maxHeapSize = '10G'
 
 		task.systemProperties['hibernate.test.validatefailureexpected'] = true
 		task.systemProperties += System.properties.findAll { it.key.startsWith( "hibernate.") }
```
	


_**Note:** Following faliures are observed in hibernate-core module when built with IBM SDK:_
  * testSetLockModeDifferentFromNONELogAWarnMessageWhenTheDialectUseFollowOnLockingIsTrue and testSetLockModeNONEDoNotLogAWarnMessageWhenTheDialectUseFollowOnLockingIsTrue from CriteriaLockingTest module
  * testQuerySetLockModeNONEDoNotLogAWarnMessageWhenTheDialectUseFollowOnLockingIsTrue from LockNoneWarmingTest module
  * testMessageException from PostgreSQL81DialectTestCase module
  * Test cases due to `mockito` exceptions.
  
The above failures are also observed on Intel x86 and can be ignored.


### References  
https://github.com/hibernate/hibernate-orm/tree/5.2.12
