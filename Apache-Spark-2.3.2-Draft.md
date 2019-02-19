## Building Apache Spark


The instructions provided below specify the steps to build Apache Spark version 2.4.0 on Linux on IBM Z for the following distributions:
* Ubuntu (16.04)


_**General Notes:**_ 	 
* _When following the steps below please use a standard permission user unless otherwise specified._

* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._


#### 1.1) Building Apache Spark

* Install the dependencies
```
sudo apt-get install -y wget tar git libtool autoconf build-essential
```

 * Download and Install IBM SDK from [here](https://developer.ibm.com/javasdk/downloads/sdk8/)
 * Download and install AdoptOpenJDK (OpenJDK8 with Eclipse OpenJ9) from [here](https://adoptopenjdk.net/archive.html?variant=openjdk8&jvmVariant=openj9)

* Download the source code
```
cd /<source_root>
git clone https://github.com/apache/spark.git
cd spark
git checkout v2.3.2
```

* Set Environment Variables
```
export JAVA_HOME=/<path to JDK>/
export PATH=$JAVA_HOME/bin:$PATH
export MAVEN_OPTS="-Xmx2g -XX:ReservedCodeCacheSize=512m"
```
* Build
```
./build/mvn -DskipTests clean package
```

* Run Tests
	* Java Tests 
	```
	cd /<source_path>/spark
	./build/mvn test -DwildcardSuites=none
	```
    
    * Scala Tests
    ```
    cd /<source_path>/spark
    ./build/mvn -Dtest=none test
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


## References
http://spark.apache.org/developer-tools.html#individual-tests
http://spark.apache.org/docs/latest/building-spark.html#specifying-the-hadoop-version-and-enabling-yarn