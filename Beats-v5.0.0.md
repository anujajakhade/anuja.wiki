# Building Beats

Beats 5.0.0 can be built and tested on Linux on z Systems on RHEL 7.2 by following these instructions.

_**General Notes:**_  

i) _When following the steps below please use a standard permission user unless otherwise specified._

ii) _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writeable directory anywhere you'd like to place it._



### Prerequisites ( RHEL 7.2 )
 
* Go 1.7.1
       -- Instructions for building Go can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Go-1.7).

* Docker >=1.10.0
       -- Instructions for building Docker can be found [here](http://www.ibm.com/developerworks/linux/linux390/docker.html).

* Python >=2.7.9
      -- Instructions for building Python can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Python-2.7.x).

* Docker-Compose >= 1.7.0
      -- Instructions for building Docker-Compose can be found [here](https://github.com/linux-on-ibm-z/docs/wiki/Building-Docker-Compose).
 

 
### Step 1 : Install the Dependencies 
* RHEL 7.2

    ```
     sudo yum install -y git make wget tar gcc libpcap.s390x libpcap-devel.s390x  python-setuptools
    ```
   * Install virtualenv for Python
   ``` 
       sudo easy_install pip
       sudo pip install virtualenv 
   ````    
    

### Step 2 : Build and Install Beats 
```
export GOPATH=$HOME
mkdir -p $GOPATH/src/github.com/elastic
cd $GOPATH/src/github.com/elastic
git clone https://github.com/elastic/beats.git
cd beats
git checkout v5.0.0
```

Compile a particular Beat by using the Makefile. For example, for Packetbeat:
```
cd packetbeat
make
```
Note : Build is successful for libbeat, filebeat, winlogbeat, packetbeat and metricbeat. 

### Step 3 : Update Scripts

The Beats use a variety of scripts based on Python to generate configuration files and documentation. The command used for this is:

```
make update
```

### Step 4 : Testing

```
make testsuite 
```
Note: Tests are passing for packetbeat, winlogbeat and filebeat .