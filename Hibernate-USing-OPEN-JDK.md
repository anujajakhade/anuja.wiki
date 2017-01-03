# Building Hibernate

Hibernate 5.2.5 can be built and tested on Linux on z Systems for  Ubuntu 16.04 by following these instructions.

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


### Step 1: Install the dependencies 

 * RHEL7.1/7.2/7.3

        sudo yum update -y
        sudo yum install -y git  wget zip unzip  -y git java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x
           
 * Ubuntu 16.04

 	 	 sudo apt-get update
		 sudo apt-get install -y git openjdk-8-jdk
			

### Step 2: Set environmental variables

   ```bash
        export JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF8
        export _JAVA_OPTIONS=-Xmx10g
        export JAVA_HOME=/usr/lib/jvm/java (RHEL7.1/7.2/7.3)
        export PATH=$JAVA_HOME:$PATH (RHEL7.1/7.2/7.3)
   ```

### Step 3: Build and install Hibernate
  1. Get the source
     ```bash
        cd /<source_root>/
        git clone git://github.com/hibernate/hibernate-orm.git
        cd hibernate-orm
        git checkout 5.2.5
     ```
     
  2. Create the required directory 
    ```bash
        mkdir -p <$HOME>/.gem/jruby/1.9
    ```

  3. Build Hibernate 
    
       *  With Open JDK

           ```bash
        ./gradlew build -x :documentation:renderGettingStartedGuides -x :documentation:renderIntegrationGuide -x :documentation:renderUserGuide -x test

       ```

  4. Run test cases(Optional)  
    
       *  With Open JDK

       ```bash
        ./gradlew test 

       ```

_**Note:** With IBM JDK, there are few test case failures which are also observed on Intel x86 VM when built using IBM JDK. These failures can be ignored._ 

 
###Reference:
https://github.com/hibernate/hibernate-orm/tree/5.2.5
