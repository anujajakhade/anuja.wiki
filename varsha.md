# Building Apache Mesos
The instructions provided below specify the steps to build Apache Mesos version 1.0.2 on IBM z Systems for RHEL 7.2, SLES 12-SP1 and Ubuntu 16.04. 

_**General Notes:**_  
* _When following the steps below please use a standard permission user unless otherwise specified_

* _A directory /\<source_root\>/ will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it_

## Step 1 : Building and Installing Apache Mesos

#####1.1) Install dependencies

   * RHEL7

      ```
      sudo yum install -y make git tar wget java-1.8.0-openjdk-devel gcc gcc-c++ patch libzip-devel zlib-devel libcurl-devel apr apr-util apr-devel subversion subversion-devel cyrus-sasl-md5 python-devel which autoconf automake libtool bzip2 
      ```
 
               