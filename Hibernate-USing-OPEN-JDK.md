# Building Hibernate

Hibernate 5.2.5 can be built and tested on Linux on z Systems for  RHEL7.1/7.2/7.3, SLES12-SP1/12-SP2 and Ubuntu 16.04/16.10 by following these instructions.

_**General Notes:**_  

* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


### Step 1: Install the dependencies 

 * RHEL7.1/7.2/7.3
            
    ```bash
         sudo yum install -y git  wget zip unzip  -y git java-1.8.0-openjdk.s390x java-1.8.0-openjdk-devel.s390x
    ```      

 * SLES12-SP1/12-SP2

    ```bash
         sudo zypper update -y
         sudo zypper install -y git  wget zip unzip  git java-1_8_0-openjdk java-1_8_0-openjdk-devel     
    ```

 * Ubuntu 16.04

    ```bash
 	    sudo apt-get update
	    sudo apt-get install -y git openjdk-8-jdk
    ```		

### Step 2: Set environmental variables

   ```bash
        export JAVA_TOOL_OPTIONS=-Dfile.encoding=UTF8
        export _JAVA_OPTIONS=-Xmx10g
        export JAVA_HOME=/usr/lib/jvm/java (RHEL7.1/7.2/7.3)
        export JAVA_HOME=/usr/lib64/jvm/java (SLES12-SP1/12-SP2)
        export PATH=$JAVA_HOME:$PATH (RHEL7.1/7.2/7.3 & SLES12-SP1/12-SP2)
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
        mkdir -p $HOME/.gem/jruby/1.9
    ```

  3. Build Hibernate 

       ```bash
        ./gradlew build -x :documentation:renderGettingStartedGuides -x :documentation:renderIntegrationGuide -x :documentation:renderUserGuide -x test
       ```

  4. Run test cases(Optional)  
    
       ```bash
        ./gradlew test 
       ```
 
###Reference:
https://github.com/hibernate/hibernate-orm/tree/5.2.5
