## Building Apache Spark


The instructions provided below specify the steps to build Apache Spark version 2.4.0 on Linux on IBM Z for the following distributions:
* Ubuntu (16.04)


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._

## Step 1: Building and Installing Hadoop

#### 1.1) Install dependencies  

```shell
 sudo apt-get update
 sudo apt-get install -y tar wget autoconf libtool automake g++ make git bzip2 curl unzip zlib1g-dev patch cmake openssl libssl-dev pkgconf python maven 
```
* Install  Protobuf 2.5.0

 ```shell
 cd /<source_root>/
 wget https://github.com/google/protobuf/releases/download/v2.5.0/protobuf-2.5.0.tar.gz
 tar zxvf protobuf-2.5.0.tar.gz
 cd protobuf-2.5.0
 ```
  
* Retrieve a generic header file from the official repository (available since version 2.6.0):
```
wget https://raw.githubusercontent.com/google/protobuf/v2.6.0/src/google/protobuf/stubs/atomicops_internals_generic_gcc.h -P src/google/protobuf/stubs/
```
 
* Edit file `src/google/protobuf/stubs/atomicops.h`, navigate to line 184, add the following lines
 ```diff
#elif defined(GOOGLE_PROTOBUF_ARCH_S390)
#include <google/protobuf/stubs/atomicops_internals_generic_gcc.h>
 ```
 
* Edit file `src/google/protobuf/stubs/platform_macros.h`, navigate to line 59, add the following lines:
```diff
#elif defined(__s390x__)
#define GOOGLE_PROTOBUF_ARCH_S390 1
#define GOOGLE_PROTOBUF_ARCH_64_BIT 1
```

* Configure the program, and run GNU make to build and install the binaries (please consult official build documentation for detailed configuration https://github.com/google/protobuf/blob/master/INSTALL.txt):
```shell
./configure
make
make check
make install
 ``` 
* Verify the installation
```shell
export LD_LIBRARY_PATH=/usr/local/lib
protoc --version
```

* Download Hadoop source code:
```shell
cd /<source_root>
wget https://github.com/apache/hadoop/archive/release-2.7.1.tar.gz
tar zxvf release-2.7.1.tar.gz
cd hadoop-release-2.7.1
```

* Edit file `./hadoop-common-project/hadoop-common/src/main/java/org/apache/hadoop/security/UserGroupInformation.java`, navigate to line 360 and change
   
    ```shell
	System.getProperty("os.arch").contains("64");
	```
    to 
	```shell
	System.getProperty("os.arch").contains("64") || System.getProperty("os.arch").contains("s390x");
	```
	This fix is only needed for version below 2.8, for more information about this fix, please see 

* Edit file `./hadoop-hdfs-project/hadoop-hdfs/src/CMakeLists.txt`  (Only IBM and Adopt)
```diff
diff --git a/home/test/hadoop-release-2.7.1/hadoop-hdfs-project/hadoop-hdfs/src/CMakeLists.txt b/home/test/hadoop_new/hadoop-release-2.7.1/hadoop-hdfs-project/hadoop-hdfs/src/CMakeLists.txt

--- a/home/test/hadoop-release-2.7.1/hadoop-hdfs-project/hadoop-hdfs/src/CMakeLists.txt
+++ b/home/test/hadoop_new/hadoop-release-2.7.1/hadoop-hdfs-project/hadoop-hdfs/src/CMakeLists.txt
@@ -113,7 +113,7 @@ else (WIN32)
     set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -g -Wall -O2")
     set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -D_REENTRANT -D_GNU_SOURCE")
     set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64")
-    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fvisibility=hidden -Wl,--no-as-needed")
+    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -fvisibility=hidden")
     set(OS_DIR main/native/libhdfs/os/posix)
     set(OS_LINK_LIBRARIES pthread)
     set(OUT_DIR target/usr/local/lib)
```

* Edit file `hadoop-common-project/hadoop-common/src/CMakeLists.txt` (Only IBM and Adopt)

```diff
diff --git a/home/test/hadoop_new/hadoop-release-2.7.1/hadoop-common-project/hadoop-common/src/CMakeLists.txt b/home/test/hadoop-release-2.7.1/hadoop-common-project/hadoop-common/src/CMakeLists.txt
index 942b19c..6aba0ea 100644
--- a/home/test/hadoop_new/hadoop-release-2.7.1/hadoop-common-project/hadoop-common/src/CMakeLists.txt
+++ b/home/test/hadoop-release-2.7.1/hadoop-common-project/hadoop-common/src/CMakeLists.txt
@@ -109,7 +109,8 @@ SET(CMAKE_FIND_LIBRARY_SUFFIXES ${STORED_CMAKE_FIND_LIBRARY_SUFFIXES})

 set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -g -Wall -O2")
 set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -D_REENTRANT -D_GNU_SOURCE")
-set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64")
+set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64 -Wl,--no-as-needed")
+#set(CMAKE_EXE_LINKER_FLAGS_PROFILE "-Wl,--no-as-needed")
 set(D main/native/src/org/apache/hadoop)
 set(T main/native/src/test/org/apache/hadoop)
```
*
Build will fail at 80%  (Only IBM and Adopt)
Run this command
```
cd /home/test/hadoop-release-2.7.1/hadoop-hdfs-project/hadoop-hdfs/target/native
/usr/bin/cc   -g -Wall -O2 -D_REENTRANT -D_GNU_SOURCE -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64 -fvisibility=hidden -Wl,--no-as-needed   CMakeFiles/test_native_mini_dfs.dir/main/native/libhdfs/test_native_mini_dfs.c.o  -o test_native_mini_dfs -rdynamic libnative_mini_dfs.a -lpthread -ldl /home/test/jdk8u192-b12_openj9-0.11.0/jre/lib/s390x/compressedrefs/libjvm.so -lpthread -Wl,-rpath,/home/test/jdk8u192-b12_openj9-0.11.0/jre/lib/s390x/compressedrefs
```

If the build fails at `hadoop-yarn` directory, follow the steps mentioned in the link (Only For IBM SDK)
https://issues.apache.org/jira/browse/HADOOP-12081
	
*  Run Maven to Create binary distribution with native code:
 
    ```shell
    mvn package -Pdist,native -DskipTests -Dtar
    ``` 

* Build will fail at `yarn-registry` module. Do the following mentioned in this patch https://issues.apache.org/jira/secure/attachment/12708708/HADOOP-11783-1.patch

#### 1.1) Build Apache Spark

* Download the source code
```
cd /<source_root>
git clone https://github.com/apache/spark.git
cd spark
git checkout v2.3.2
```
* Download and Install IBM SDK from here https://developer.ibm.com/javasdk/downloads/sdk8/
* Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from here. https://adoptopenjdk.net/archive.html?variant=openjdk8&jvmVariant=openj9

* Set Environment Variables
```
export JAVA_HOME=/<path to JDK>/
export PATH=$JAVA_HOME/bin:$PATH
export MAVEN_OPTS="-Xmx2g -XX:ReservedCodeCacheSize=512m"
```
* Build
```
./build/mvn -Pyarn -Phadoop-2.7 -Dhadoop.version=2.7.1 -Phive -Phive-thriftserver  -Pmesos -Pkubernetes -Pkafka-0-8 -Pflume -DskipTests package
```

* We need to manually build the JAR and replace the original
```
cp ${hadoop.jar} $HOME/.m2/repository/org/apache/hadoop/hadoop-common/2.7.1/hadoop-common-2.7.1.jar
sudo mkdir -p /usr/lib/hadoop/lib/native
cp /<path to built hadoop native libs>/native/* /usr/lib/hadoop/lib/native
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib/hadoop/lib/native
```

* Run Tests
```
cd /<source_path>/spark
build/mvn test
```

* Shell tests
```
cd /<source_path>/spark
./bin/spark-shell
scala> val textFile = spark.read.textFile("README.md")
2019-01-24 04:00:47 WARN  SizeEstimator:66 - Failed to check whether UseCompressedOops is set; assuming yes
2019-01-24 04:01:09 WARN  ObjectStore:6666 - Version information not found in metastore. hive.metastore.schema.verification is not enabled so recording the schema version 1.2.0
2019-01-24 04:01:10 WARN  ObjectStore:568 - Failed to get database default, returning NoSuchObjectException
2019-01-24 04:01:12 WARN  ObjectStore:568 - Failed to get database global_temp, returning NoSuchObjectException
textFile: org.apache.spark.sql.Dataset[String] = [value: string]

scala>

scala> textFile.count()
res0: Long = 103

scala> textFile.first()
res1: String = # Apache Spark

scala> val linesWithSpark = textFile.filter(line => line.contains("Spark"))
linesWithSpark: org.apache.spark.sql.Dataset[String] = [value: string]

scala>  textFile.filter(line => line.contains("Spark")).count()
res2: Long = 20

```

Create a file `SimpleApp.py` with below contents
```
"""SimpleApp.py"""
from pyspark.sql import SparkSession

logFile = "/home/test/spark/README.md"  # Should be some file on your system
spark = SparkSession.builder.appName("SimpleApp").getOrCreate()
logData = spark.read.text(logFile).cache()

numAs = logData.filter(logData.value.contains('a')).count()
numBs = logData.filter(logData.value.contains('b')).count()

print("Lines with a: %i, lines with b: %i" % (numAs, numBs))

spark.stop()
```

Steps to set Hadoop native libraries

## References
http://spark.apache.org/developer-tools.html#individual-tests
http://spark.apache.org/docs/latest/building-spark.html#specifying-the-hadoop-version-and-enabling-yarn