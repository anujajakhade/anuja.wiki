# Building  Git 
Below versions of Git are available in respective distributions at the time of this recipe creation:   

*    RHEL 6.8 has ` 1.7.1`
*    RHEL (7.1, 7.2, 7.3) has ` 1.8.3.1`
*    SLES 11 SP4  has ` 1.7.12.4-0.11.2`
*    SLES (12, 12 SP1, 12 SP2) has ` 1.8.5.6-18.1`
*    Ubuntu 16.04 has ` 2.7.4`
*    Ubuntu 16.04 has ` 2.9.3`

The instructions provided below specify the steps to build Git version 2.12.0 on IBM z Systems for following distributions:
* RHEL (6.8, 7 .1, 7.2, 7.3) 
* SLES (11 SP4, 12, 12 SP1, 12 SP2)
* Ubuntu (16.04, 16.10)

_**General Notes:**_   
* _When following the steps below please use a standard permission user unless otherwise specified ._
* _A directory `/<source_root>/` will be referred to in these instructions, this is a temporary writable directory anywhere you'd like to place it._


##Step 1: Building and Installing Git

####1.1)Install dependencies

* RHEL 6.8

```bash
sudo yum install -y asciidoc make  autoconf wget tar gcc-c++ opnessl-devel zlib-devel curl-devel expat-devel perl-devel gettext-devel xmlto.s390x docbook-simple.noarch

```

* RHEL (7.1, 7.2, 7.3)

```bash
sudo yum install -y asciidoc wget autoconf make tar gcc-c++ opnessl-devel zlib-devel curl-devel expat-devel perl-devel gettext-devel xmlto.s390x docbook-simple.noarch

```

* SLES 11 SP4

```bash
sudo zypper install -y wget gzip make tar asciidoc autoconf libxml-devel gcc-c++ zlib-devel xmlto libexpat-devel libcurl-devel openssl libopenssl-devel perl perl-Prima gettext-tools perl-gettext glibc-locale gcc47-locale  libstdc++6-locale

```

* SLES (12, 12 SP1, 12 SP2)

```bash
sudo zypper install -y wget tar autoconf make gcc-c++ libopenssl-devel curl-devel libxslt-devel libexpat-devel gettext-tools perl-gettext asciidoc libxslt-devel xmlto  glibc-locale gcc48-locale gcc-locale libstdc++6-locale

```

* Ubuntu (16.04, 16.10)

```bash
sudo apt-get update -y
sudo apt-get install -y autoconf gcc make zlib1g-dev gettext asciidoc
```

####1.2)Download the Git source code and install Git

* RHEL (7.1, 7.2, 7.3), SLES (12, 12 SP1, 12 SP2), Ubuntu(16.04, 16.10)
```bash
cd /<source_root>/
wget https://github.com/git/git/archive/v2.12.0.tar.gz
tar  -xvzf v2.12.0.tar.gz
cd /<source_root>/git-2.12.0
autoconf
./configure --prefix=/usr
make all doc
sudo make install install-doc install-html
```

* SLES 11 SP4

```bash
cd /<source_root>/
wget https://github.com/git/git/archive/v2.12.0.tar.gz
tar  -xvf v2.12.0
cd /<source_root>/git-2.12.0
autoconf
./configure --prefix=/usr
make 
sudo make install
```

##Step 2: Testing

####2.1) Run all test cases
```bash

     make test
```
####2.2) Verify the version
```bash

     git --version
```

##References:
https://github.com/git/git

https://git-scm.com/downloads