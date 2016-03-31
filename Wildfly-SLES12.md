### Building WildFly 10

_**General Notes:**_ 	 
_When following the steps below please use a standard permission user unless otherwise specified._

WildFly 10 has been successfully built and tested for Linux on z Systems. The following instructions can be used for SLES12.

### Version
10.0

### Section 1: Install the following Dependencies
*	jdk 1.8
*	maven 3.3.3

SLES12:
```
zypper install -y git-core \
	wget \
	tar 	
	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/l/libXi-1.7.4-3.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/l/libX11-1.6.3-2.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/l/libX11-common-1.6.3-2.fc23.noarch.rpm 
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/l/libXext-1.3.3-3.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/t/tzdata-java-2015e-1.fc23.noarch.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/l/lksctp-tools-1.0.16-4.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/l/libXrender-0.9.9-2.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/l/libffi-3.1-8.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/a/alsa-lib-1.0.29-2.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/g/giflib-4.1.6-13.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/l/libjpeg-turbo-1.4.1-1.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/p/p11-kit-0.23.1-4.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/n/nss-softokn-freebl-3.19.3-2.fc24.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/l/libstdc++-5.1.1-4.fc23.s390.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/m/make-4.0-5.1.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/c/crypto-policies-20150518-2.gitffe885e.fc23.noarch.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/o/openssl-libs-1.0.2d-1.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/p/p11-kit-trust-0.23.1-4.fc23.s390x.rpm		
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/c/ca-certificates-2015.2.4-3.fc23.noarch.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/l/lua-5.3.0-4.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/j/javapackages-tools-4.6.0-6.fc23.noarch.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/l/lcms2-2.7-2.fc23.s390.rpm		
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/l/lcms-libs-1.19-15.fc23.s390.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390/os/Packages/c/compat-libffi-3.0.10-7.fc23.s390.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/l/libXtst-1.2.2-5.fc23.s390.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/j/java-1.8.0-openjdk-headless-1.8.0.60-10.b24.fc24.s390x.rpm	
	get ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/t/ttmkfdir-3.0.9-46.fc23.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/x/xorg-x11-fonts-Type1-7.5-15.fc23.noarch.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/j/java-1.8.0-openjdk-1.8.0.60-10.b24.fc24.s390x.rpm	
	wget ftp://rpmfind.net/linux/fedora-secondary/development/rawhide/s390x/os/Packages/j/java-1.8.0-openjdk-devel-1.8.0.60-10.b24.fc24.s390x.rpm	

	zypper --non-interactive remove libX11-data 
	rpm -ivh --nodeps libX11-common-1.6.3-2.fc23.noarch.rpm 
	rpm -ivh --nodeps libX11-1.6.3-2.fc23.s390x.rpm 
	rpm -ivh --nodeps libXext-1.3.3-3.fc23.s390x.rpm 	
	rpm -ivh --nodeps libXi-1.7.4-3.fc23.s390x.rpm 	
	rpm -ivh --nodeps tzdata-java-2015e-1.fc23.noarch.rpm	
	rpm -ivh --nodeps lksctp-tools-1.0.16-4.fc23.s390x.rpm	
	rpm -ivh --nodeps libXrender-0.9.9-2.fc23.s390x.rpm	
	rpm -ivh --nodeps libffi-3.1-8.fc23.s390x.rpm	
	rpm -ivh --nodeps alsa-lib-1.0.29-2.fc23.s390x.rpm	
	rpm -ivh --nodeps giflib-4.1.6-13.fc23.s390x.rpm	
	rpm -ivh --nodeps libjpeg-turbo-1.4.1-1.fc23.s390x.rpm	
	zypper --non-interactive remove p11-kit-tools-0.20.3-1.6.s390x	
	zypper --non-interactive remove libp11-kit0	
	rpm -ivh --nodeps p11-kit-0.23.1-4.fc23.s390x.rpm	
	rpm -ivh --nodeps nss-softokn-freebl-3.19.3-2.fc24.s390x.rpm	
	rpm -ivh --nodeps libstdc++-5.1.1-4.fc23.s390.rpm	
	rpm -ivh --nodeps make-4.0-5.1.fc23.s390x.rpm	
	rpm -ivh --nodeps crypto-policies-20150518-2.gitffe885e.fc23.noarch.rpm	
	rpm -ivh --nodeps openssl-libs-1.0.2d-1.fc23.s390x.rpm	
	zypper --non-interactive remove p11-kit-0.20.3-4.1.s390x	
	rpm -ivh --nodeps p11-kit-trust-0.23.1-4.fc23.s390x.rpm	
	rpm -ivh --nodeps ca-certificates-2015.2.4-3.fc23.noarch.rpm	
	rpm -ivh --nodeps lua-5.3.0-4.fc23.s390x.rpm	
	rpm -ivh --nodeps javapackages-tools-4.6.0-6.c23.noarch.rpm	
	rpm -ivh --nodeps lcms2-2.7-2.fc23.s390.rpm	
	rpm -ivh --nodeps lcms-libs-1.19-15.fc23.s390.rpm	
	rpm -ivh --nodeps compat-libffi-3.0.10-7.fc23.s390.rpm	
	rpm -ivh --nodeps libXtst-1.2.2-5.fc23.s390.rpm	
	rpm -ivh --nodeps java-1.8.0-openjdk-headless-1.8.0.60-10.b24.fc24.s390x.rpm
	rpm -ivh --nodeps ttmkfdir-3.0.9-46.fc23.s390x.rpm	
	rpm -ivh --nodeps xorg-x11-fonts-Type1-7.5-15.fc23.noarch.rpm	
	rpm -ivh --nodeps java-1.8.0-openjdk-1.8.0.60-10.b24.fc24.s390x.rpm	
	rpm -ivh --nodeps java-1.8.0-openjdk-devel-1.8.0.60-10.b24.fc24.s390x.rpm	

```
### Section 2: Build and Install WildFly 10
1. Clone the Source from Git

        git clone https://github.com/wildfly/wildfly.git
		git checkout -t 10.0.0.CR4
        
2. Download apache-maven 3.3.3

        wget http://www.eu.apache.org/dist/maven/maven-3/3.3.3/binaries/apache-maven-3.3.3-bin.tar.gz
        tar -xvzf apache-maven-3.3.3-bin.tar.gz
		
3. Set the Environment Variables

        export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk
        export PATH=$PATH:$JAVA_HOME/bin
        export PATH=$PATH:/wildfly/apache-maven-3.3.3/bin
        export PATH=$PATH:/wildfly/build/target/wildfly-10.0.0.CR1-SNAPSHOT/bin
        export MAVEN_OPTS="-Xmx512m -XX:MaxPermSize=1024m"
        export _JAVA_OPTIONS="-Xmx10g"
        export JBOSS_HOME=/wildfly/build/target/wildfly-10.0.0.CR1-SNAPSHOT
	
4. Build the WildFly 10 Source

        mvn install

5. Change local host Binding

	WildFly server cannot be directly accessed with the default configuration from external system.
	Change local host binding from 127.0.0.1 to 0.0.0.0 in the following files
	
		wildfly-10.0.0.CR1-SNAPSHOT/standalone/configuration/standalone.xml
		wildfly-10.0.0.CR1-SNAPSHOT/standalone/configuration/domain.xml
	
	
6. Run the server 

	    Standalone Mode
	    sh <wildfly>/build/src/main/resources/bin/standalone.sh
	    Domain Mode
	    sh <wildfly>/build/src/main/resources/bin/domain.sh

### References:
https://wildfly.org
