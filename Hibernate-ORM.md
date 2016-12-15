# Building Hibernate

Hibernate 5.2.5 can be built and tested on Linux on z Systems for  Ubuntu 16.04 by following these instructions.

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


### Step 1: Install the Dependencies 

 * Ubuntu 16.04
	
	*  With IBM JDK:   

	   Download IBM Java 8 sdk binary from [IBM Java 8](http://www.ibm.com/developerworks/java/jdk/linux/download.html) and follow the instructions as per given in the link.  

    	_**Note:** Set JAVA_HOME to your defined java path. Also set JAVA_HOME/bin to PATH variable properly._

			sudo apt-get update
			sudo apt-get install -y git wget gradle

	*  With Open JDK:
		
			sudo apt-get update
			sudo apt-get install -y git openjdk-8-jdk
			

### Step 2: Set environmental variables
   ```
        export JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF8
        export _JAVA_OPTIONS=-Xmx10g
   ```

### Step 3: Build and install Hibernate
  1. Get the source
     ```
        cd /<source_root>/
        git clone git://github.com/hibernate/hibernate-orm.git
        cd hibernate-orm
        git checkout 5.2.5
     ```
     
  2. Create the required directory 
    ```
        mkdir -p <$HOME>/.gem/jruby/1.9
    ```

  3. Build Hibernate 
    
       *  With IBM JDK: 

           ```
        gradle build -x :documentation:renderGettingStartedGuides -x :documentation:renderIntegrationGuide -x :documentation:renderUserGuide -x test

       ```
       *  With Open JDK: 

           ```
        ./gradlew build -x :documentation:renderGettingStartedGuides -x :documentation:renderIntegrationGuide -x :documentation:renderUserGuide -x test

       ```

  4. Run test cases(Optional)  
    
       *   With IBM JDK: 

       ```
        gradle test -Dtests.haltonfailure=false

       ```
       *  With Open JDK: 

       ```
        ./gradlew test 

       ```

_**Note:** With IBM JDK, there are few test case failures which are also observed on Intel x86 VM when built using IBM JDK. These failures can be ignored._ 

 
###Reference:
https://github.com/hibernate/hibernate-orm/tree/5.2.5
