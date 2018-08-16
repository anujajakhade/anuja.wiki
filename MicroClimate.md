**MicroClimate Changes**

1) Install the following dependencies
  
  ```
  * openjdk
  * maven
  * zip unzip curl docker-compose (https://github.com/linux-on-ibm-z/docs/wiki/Building-Docker-Compose)
  * docker (https://docs.docker.com/install/linux/docker-ce/ubuntu/ )
  ```

* Get the source code
```
git clone https://github.ibm.com/dev-ex/microclimate
docker login sys-mcs-docker-local.artifactory.swg-devops.com -u <w3id> -p <password>
cd microclimate
./run.sh
```

**Errors Observed and the fixes done**


* Do following changes in for `theia` in `docker/theia/Dockerfile`

 _Following changes are need in theia Dockerfile to build theia from source for s390x.
 Else we will face "exec format error" while running the binary_

```diff --git a/docker/theia/Dockerfile b/docker/theia/Dockerfile
index 48f4e08..e1b242f 100644
--- a/docker/theia/Dockerfile
+++ b/docker/theia/Dockerfile
@@ -8,58 +8,134 @@
 # restricted by GSA ADP Schedule Contract with IBM Corp.
 #*******************************************************************************

-FROM ibmcom/ibmnode:8 as theia-build
+FROM ibmcom/ibmnode-s390x as theia-build

 RUN apt-get update \
-  && apt-get install -y curl apt-transport-https \
-  && curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | apt-key add - \
-  && echo "deb https://dl.yarnpkg.com/debian/ stable main" | tee /etc/apt/sources.list.d/yarn.list \
-  && apt-get update \
-  && apt-get install -y yarn \
-  && rm -rf /var/lib/apt/lists/*
+&& apt-get install -y make golang-1.10 curl tar wget git unzip phantomjs build-essential libexpat-dev libcurl4-openssl-dev zlib1g-dev python bash
+ENV PATH=/usr/lib/go-1.10/bin:$PATH
+ENV QT_QPA_PLATFORM=offscreen

 WORKDIR /home/theia
-
-RUN mkdir extensions
-
-COPY extensions/defaultview-extension /home/theia/extensions/defaultview-extension
-RUN cd extensions/defaultview-extension \
-&& yarn install --frozen-lockfile \
-  && rm -fr node_modules \
-  && yarn cache clean \
-  && cd ../..
-
-COPY extensions/switchws-extension /home/theia/extensions/switchws-extension
-RUN cd extensions/switchws-extension \
-  && yarn install --frozen-lockfile \
-  && rm -fr node_modules \
-  && yarn cache clean \
-  && cd ../..
-
-COPY extensions/xml-ls /home/theia/extensions/xml-ls
-RUN cd extensions/xml-ls \
-  && yarn install --frozen-lockfile \
-  && rm -fr node_modules \
-  && yarn cache clean \
-  && cd ../.. \
-  mkdir -p extensions/xml-ls/lib/node/server
-COPY ibm-xml-server-all.jar extensions/xml-ls/lib/node/server/
-
-# If the yarn.lock needs to be regenerated,
-# remove the --frozen-lockfile option, and
-# make a backup of the file as it is before
-# the "yarn remove.." call.  Then copy
-# that backup out of the container and
-# commit it to the repo.
-COPY package.json yarn.lock ./
-RUN yarn install --frozen-lockfile \
-    && yarn theia build \
-    && cp yarn.lock yarn.lock.bak \
-    && yarn remove "@theia/cli" \
-    && rm -rf ./node_modules/electron \
-    && yarn cache clean
-
-#----
+COPY settings.json /root/.theia/settings.json
+#Install Nodejs
+RUN cd /home/theia \
+&& wget https://nodejs.org/dist/v8.9.4/node-v8.9.4-linux-s390x.tar.gz \
+&& tar xzf node-v8.9.4-linux-s390x.tar.gz
+ENV PATH=$WORK_DIR/node-v8.9.4-linux-s390x/bin:$PATH
+RUN node -v
+
+#Install Yarn
+RUN npm install -g yarn@1.2.1
+
+#Installing PhantomJS
+RUN apt-get install -y phantomjs
+
+#Download Theia source code
+RUN cd /home/theia \
+&& git clone https://github.com/theia-ide/theia \
+&& cd theia \
+&& git checkout v0.3.10 \
+&& yarn 2>&1 | tee testlogbuild \
+&& yarn run build \
+
+#Build vscode-ripgrep and dugite-native from source on s390x
+
+#Install vscode-ripgrep
+&& cd /home/theia \
+&& wget https://static.rust-lang.org/dist/rust-1.25.0-s390x-unknown-linux-gnu.tar.gz \
+&& tar -xzf rust-1.25.0-s390x-unknown-linux-gnu.tar.gz \
+&& cd rust-1.25.0-s390x-unknown-linux-gnu \
+&& ./install.sh \
+&& cargo install ripgrep
+ENV PATH=$HOME/.cargo/bin:$PATH
+RUN cp -a $HOME/.cargo/bin $WORK_DIR/theia/node_modules/vscode-ripgrep/ \
+#Install dugite-native
+&& cd /home/theia \
+&& git clone https://github.com/desktop/dugite-native.git \
+&& cd dugite-native/ \
+&& git checkout v2.17.0 \
+&& cp ./script/build-arm64.sh ./script/build-s390x.sh \
+&& git submodule update --init --recursive \
+
+&& cat << 'EOF' > script/build-s390x.patch \
+diff --git a/script/build-arm64.sh b/script/build-arm64.sh \
+index 807c7f7..4a5099d 100755 \
+--- a/script/build-arm64.sh \
++++ b/script/build-arm64.sh \
+@@ -6,27 +6,44 @@ \
+ SOURCE=$1 \
+ DESTINATION=$2 \
+ BASEDIR=$3 \
+- \
++GIT_LFS_VERSION=2.4.0 \
+ mkdir -p $DESTINATION \
+
+-docker run --rm --privileged multiarch/qemu-user-static:register --reset \
+-docker run -it \
+---mount type=bind,source=$BASEDIR,target=$BASEDIR \
+---mount type=bind,source=$DESTINATION,target=$DESTINATION \
+--e "SOURCE=$SOURCE" \
+--e "DESTINATION=$DESTINATION" \
+--w=$BASEDIR \
+---rm multiarch/debian-debootstrap:arm64-jessie sh $BASEDIR/script/build-arm64-git.sh \
+-cd - > /dev/null \
++echo " -- Building git at $SOURCE to $DESTINATION" \
++ \
++cd $SOURCE \
++make clean \
++DESTDIR="$DESTINATION" make strip install prefix=/ \
++           NO_PERL=1 \
++           NO_TCLTK=1 \
++           NO_GETTEXT=1 \
++           NO_OPENSSL=1 \
++           NO_INSTALL_HARDLINKS=1 \
++           CC='gcc' \
++           CFLAGS='-Wall -g -O2 -fstack-protector --param=ssp-buffer-size=4 -Wformat -Werror=format-security -U_FORTIFY_SOURCE' \
++           LDFLAGS='-Wl,-Bsymbolic-functions -Wl,-z,relro' \
++ \
++echo "-- Removing server-side programs" \
++rm "$DESTINATION/bin/git-cvsserver" \
++rm "$DESTINATION/bin/git-receive-pack" \
++rm "$DESTINATION/bin/git-upload-archive" \
++rm "$DESTINATION/bin/git-upload-pack" \
++rm "$DESTINATION/bin/git-shell" \
++ \
++echo "-- Removing unsupported features" \
++rm "$DESTINATION/libexec/git-core/git-svn" \
++rm "$DESTINATION/libexec/git-core/git-remote-testsvn" \
++rm "$DESTINATION/libexec/git-core/git-p4" \
++chmod 777 "$DESTINATION/libexec/git-core" \
+
+echo "-- Building Git LFS" \
+ go get github.com/git-lfs/git-lfs \
+ GOPATH=`go env GOPATH` \
+ cd $GOPATH/src/github.com/git-lfs/git-lfs \
+ git checkout "v${GIT_LFS_VERSION}" \
+-$GOPATH/src/github.com/git-lfs/git-lfs/script/bootstrap -arch arm64 -os linux \
++$GOPATH/src/github.com/git-lfs/git-lfs/script/bootstrap -arch s390x -os linux \
+ echo "-- Bundling Git LFS" \
+-GIT_LFS_FILE=$GOPATH/src/github.com/git-lfs/git-lfs/bin/releases/linux-arm64/git-lfs-$GIT_LFS_VERSION/git-lfs \
++GIT_LFS_FILE=$GOPATH/src/github.com/git-lfs/git-lfs/bin/releases/linux-s390x/git-lfs-$GIT_LFS_VERSION/git-lfs \
+ SUBFOLDER="$DESTINATION/libexec/git-core" \
+ cp $GIT_LFS_FILE $SUBFOLDER \
+EOF \
+
+&& cd script \
+&&  patch build-s390x.sh < build-s390x.patch \
+&& sed -i -e '/exit 1/ c\  bash "$DIR/build-s390x.sh" $SOURCE $DESTINATION $BASEDIR' build.sh \
+&& sed -i -e '/exit 1/ c\  GZIP_FILE="dugite-native-$VERSION-s390x.tar.gz"\n\  LZMA_FILE="dugite-native-$VERSION-s390x.lzma"' package.sh \
+
+#Build dugite-native
+&& cd $WORK_DIR/dugite-native \
+&& bash ./script/build.sh \
+&& bash ./script/package.sh \
+#Replace dugite-native binary
+&& rm -rf $WORK_DIR/theia/node_modules/dugite/git/* \
+&& cp $WORK_DIR/dugite-native/output/dugite-native-v2.17.0-s390x.tar.gz $WORK_DIR/theia/node_modules/dugite/git \
+&& cd $WORK_DIR/theia/node_modules/dugite/git \
+&& tar -xzf dugite-native-v2.17.0-s390x.tar.gz \
+&& cd /home/theia/theia/examples/browser \
+&& yarn run start --hostname 0.0.0.0 &

 FROM ibmjava:8-sdk as java-base

@@ -74,7 +150,7 @@ RUN apt-get update \
   && apt-get install -y software-properties-common \
   && add-apt-repository ppa:git-core/ppa \
   && apt-get update \
-  && apt-get install -y git=1:2.18.0-0ppa1~ubuntu16.04.1 \
+#  && apt-get install -y git=1:2.18.0-0ppa1~ubuntu16.04.1 \
   && apt-get --purge autoremove -y software-properties-common \
   && apt-get clean \
   && rm -rf /var/lib/apt/lists/*
@@ -110,4 +186,6 @@ LABEL org.label-schema.name="Microclimate Theia" org.label-schema.description="M
   org.label-schema.url="https://microclimate-dev2ops.github.io/" \
   org.label-schema.vcs-url="https://github.ibm.com/dev-ex/microclimate" org.label-schema.vendor="IBM"

+#ENTRYPOINT [ "bash" ]
 ENTRYPOINT [ "./start.sh" ]
+

```

* Do following changes in `portal` Dockerfile `docker/portal/Dockerfile`

```diff --git a/docker/portal/Dockerfile b/docker/portal/Dockerfile
index 13481e0..863a429 100644
--- a/docker/portal/Dockerfile
+++ b/docker/portal/Dockerfile
@@ -7,8 +7,8 @@
 # US Government Users Restricted Rights - Use, duplication or disclosure
 # restricted by GSA ADP Schedule Contract with IBM Corp.
 #*******************************************************************************
-FROM node:8-alpine

+FROM s390x/ubuntu:18.04
 LABEL org.label-schema.name="Microclimate Portal" org.label-schema.description="Microclimate Portal" \
   org.label-schema.url="https://microclimate-dev2ops.github.io/" \
   org.label-schema.vcs-url="https://github.ibm.com/dev-ex/microclimate-devops" org.label-schema.vendor="IBM"
@@ -19,28 +19,19 @@ LABEL org.label-schema.name="Microclimate Portal" org.label-schema.description="

 # wget required for Jmeter running in Portal
 # python and make required for passport-ldapauth
-RUN apk --update add docker zip git grep bash sudo curl wget ca-certificates openssl binutils xz python make
+RUN apt-get update -y && apt-get install -y docker zip git grep bash sudo curl wget ca-certificates openssl binutils python make npm

 RUN rm -rf /var/lib/apt/lists/*

 ## JMETER INSTALLATION START
-
-RUN GLIBC_VER="2.25-r0" \
-    && ALPINE_GLIBC_REPO="https://github.com/sgerrand/alpine-pkg-glibc/releases/download" \
-    && curl -Ls ${ALPINE_GLIBC_REPO}/${GLIBC_VER}/glibc-${GLIBC_VER}.apk > /tmp/${GLIBC_VER}.apk \
-    && apk add --allow-untrusted /tmp/${GLIBC_VER}.apk \
-    && curl -Ls https://www.archlinux.org/packages/core/x86_64/gcc-libs/download > /tmp/gcc-libs.tar.xz \
-    && mkdir /tmp/gcc \
-    && tar -xf /tmp/gcc-libs.tar.xz -C /tmp/gcc \
-    && mv /tmp/gcc/usr/lib/libgcc* /tmp/gcc/usr/lib/libstdc++* /usr/glibc-compat/lib \
-    && strip /usr/glibc-compat/lib/libgcc_s.so.* /usr/glibc-compat/lib/libstdc++.so* \
-    && rm -rf /tmp/${GLIBC_VER}.apk /tmp/gcc /tmp/gcc-libs.tar.xz /var/cache/apk/*
-
+## JAVA INSTALLATION
+RUN apt-get update && apt-get install -y --no-install-recommends wget ca-certificates
+RUN rm -rf /var/lib/apt/lists/*

 ENV JAVA_VERSION 1.8.0_sr5fp16

 RUN set -eux; \
-    ARCH="$(apk --print-arch)"; \
+    ARCH="$(dpkg --print-architecture)"; \
     case "${ARCH}" in \
        amd64|x86_64) \
          ESUM='804d36d8e0f2cd13a73f88841073804688cdb02492d76ae1a1ba77dd56c72481'; \
@@ -130,8 +121,7 @@ COPY ./jmeter /jmeter

 RUN mkdir -m 777 -p microclimate-workspace

-RUN adduser -D -S newuser
-
+RUN useradd -m newuser
 EXPOSE 9090

 # Copy the license files to the root directory
@@ -139,3 +129,4 @@ EXPOSE 9090
 COPY LICENSE /LICENSE

 CMD [ "npm", "start" ]
+

```


* Do following changes in `start.sh` in `docker/theia`

_Have just changed the path to main.js_
```
root@microclimate-anuja:~/microclimate/microclimate/docker/theia# git diff start.sh
diff --git a/docker/theia/start.sh b/docker/theia/start.sh
index 3b6f0f9..612ce0c 100644
--- a/docker/theia/start.sh
+++ b/docker/theia/start.sh
@@ -12,7 +12,7 @@ if [[ "$1" == "--tls" ]] ; then
        -keyout data/certkey.key \
        -out data/cert.crt > /dev/null 2>&1

-    node src-gen/backend/main.js \
+    node theia/examples/browser/src-gen/backend/main.js \
         --ssl \
         --cert data/cert.crt \
         --certkey data/certkey.key \
@@ -21,7 +21,7 @@ if [[ "$1" == "--tls" ]] ; then
         /microclimate-workspace

 else
-    node src-gen/backend/main.js \
+    node theia/examples/browser/src-gen/backend/main.js \
         --hostname=0.0.0.0 \
         --port=${THEIA_PORT} \
         /microclimate-workspace

```

* Do following changes in `file-watcher` Dockerfile

_Following changes are needed to build s390x specific`kubectl` and `helm`_

```diff --git a/docker/file-watcher/Dockerfile b/docker/file-watcher/Dockerfile
index aff25bb..1ce883c 100644
--- a/docker/file-watcher/Dockerfile
+++ b/docker/file-watcher/Dockerfile
@@ -8,23 +8,13 @@
 # restricted by GSA ADP Schedule Contract with IBM Corp.
 #*******************************************************************************

-FROM node:8-alpine
-
+FROM s390x/ubuntu:18.04
 LABEL org.label-schema.name="Microclimate File Watcher" org.label-schema.description="Microclimate File Watcher Service" \
   org.label-schema.url="https://microclimate-dev2ops.github.io/" \
   org.label-schema.vcs-url="https://github.ibm.com/dev-ex/microclimate-devops" org.label-schema.vendor="IBM"

-RUN apk --update add docker inotify-tools bash curl wget ca-certificates openssl binutils xz \
-    && GLIBC_VER="2.25-r0" \
-    && ALPINE_GLIBC_REPO="https://github.com/sgerrand/alpine-pkg-glibc/releases/download" \
-    && curl -Ls ${ALPINE_GLIBC_REPO}/${GLIBC_VER}/glibc-${GLIBC_VER}.apk > /tmp/${GLIBC_VER}.apk \
-    && apk add --allow-untrusted /tmp/${GLIBC_VER}.apk \
-    && curl -Ls https://www.archlinux.org/packages/core/x86_64/gcc-libs/download > /tmp/gcc-libs.tar.xz \
-    && mkdir /tmp/gcc \
-    && tar -xf /tmp/gcc-libs.tar.xz -C /tmp/gcc \
-    && mv /tmp/gcc/usr/lib/libgcc* /tmp/gcc/usr/lib/libstdc++* /usr/glibc-compat/lib \
-    && strip /usr/glibc-compat/lib/libgcc_s.so.* /usr/glibc-compat/lib/libstdc++.so* \
-    && rm -rf /tmp/${GLIBC_VER}.apk /tmp/gcc /tmp/gcc-libs.tar.xz /var/cache/apk/*
+RUN apt-get update -y && apt-get install -y docker inotify-tools bash curl wget ca-certificates openssl binutils npm
+

 ARG MAVEN_MAJOR_VERSION=3.5
 ARG MAVEN_METADATA_URL=https://repo.maven.apache.org/maven2/org/apache/maven/apache-maven/maven-metadata.xml
@@ -32,7 +22,7 @@ ARG MAVEN_METADATA_URL=https://repo.maven.apache.org/maven2/org/apache/maven/apa
 ENV JAVA_VERSION_PREFIX 1.8.0

 RUN set -eux; \
-    ARCH="$(apk --print-arch)"; \
+    ARCH="$(dpkg --print-architecture)"; \
     case "${ARCH}" in \
        amd64|x86_64) \
          YML_FILE='sdk/linux/x86_64/index.yml'; \
@@ -73,13 +63,15 @@ RUN set -eux; \
     rm -rf icc;

 ENV JAVA_HOME=/opt/ibm/java/jre \
-    PATH=/opt/ibm/java/bin:$PATH \
-    HELM_HOME=/root/.helm
+PATH=/opt/ibm/java/bin:$PATH \
+HELM_HOME=/root/.helm

 RUN mkdir -p /usr/share/maven /usr/share/maven/ref \
- && MAVEN_VERSION=$(wget -qO- ${MAVEN_METADATA_URL} | grep ${MAVEN_MAJOR_VERSION} | sed -n 's/\s*<version>\(.*\)<.*>/\1/p' | tail -n1) \
- && MAVEN_URL=https://search.maven.org/remotecontent?filepath=org/apache/maven/apache-maven/${MAVEN_VERSION}/apache-maven-${MAVEN_VERSION}-bin.tar.gz \
- && curl -fsSL -o /tmp/apache-maven.tar.gz ${MAVEN_URL} \
+&& MAVEN_VERSION=$(wget -qO- ${MAVEN_METADATA_URL} | grep ${MAVEN_MAJOR_VERSION} | sed -n 's/\s*<version>\(.*\)<.*>/\1/p' | tail -n1) \
+&&   MAVEN_URL=https://search.maven.org/remotecontent?filepath=org/apache/maven/apache-maven/${MAVEN_VERSION}/apache-maven-${MAVEN_VERSION}-bin.tar.gz \
+&& echo $MAVEN_VERSION \
+&& echo $MAVEN_URL \
+&&  curl -fsSL -o /tmp/apache-maven.tar.gz ${MAVEN_URL} \
  && export SHA="$(curl ${MAVEN_URL}.sha1)" \
  && echo "${SHA}  /tmp/apache-maven.tar.gz" | sha1sum -c - \
  && tar -xzf /tmp/apache-maven.tar.gz -C /usr/share/maven --strip-components=1 \
@@ -89,13 +81,38 @@ RUN mkdir -p /usr/share/maven /usr/share/maven/ref \
 RUN rm -rf /var/lib/apt/lists/*

 # Install kubectl and helm
-RUN curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/amd64/kubectl
+RUN curl -LO https://storage.googleapis.com/kubernetes-release/release/$(curl -s https://storage.googleapis.com/kubernetes-release/release/stable.txt)/bin/linux/s390x/kubectl
 RUN chmod +x ./kubectl
 RUN mv ./kubectl /usr/local/bin/kubectl
-RUN curl https://raw.githubusercontent.com/kubernetes/helm/master/scripts/get > get_helm.sh
-RUN chmod 700 get_helm.sh
-RUN ./get_helm.sh --version v2.7.2
-
+#RUN curl https://raw.githubusercontent.com/kubernetes/helm/master/scripts/get > get_helm.sh
+#RUN chmod 700 get_helm.sh
+#RUN ./get_helm.sh --version v2.7.2
+
+RUN apt-get update -y && apt-get install -y git make mercurial wget golang-1.9 \
+&& wget https://storage.googleapis.com/golang/go1.9.2.linux-s390x.tar.gz \
+&& chmod ugo+r go1.9.2.linux-s390x.tar.gz \
+&& tar -C /usr/local -xzf go1.9.2.linux-s390x.tar.gz \
+&& export PATH=$PATH:/usr/local/go/bin \
+&& go version
+ENV  GOPATH=/ \
+PATH=$GOPATH/bin:$PATH \
+PATH=/usr/lib/go-1.9/bin:$PATH
+RUN  cd $GOPATH \
+&& wget https://github.com/Masterminds/glide/releases/download/v0.13.0/glide-v0.13.0-linux-s390x.tar.gz \
+&& tar -xzf glide-v0.13.0-linux-s390x.tar.gz \
+&& export PATH=$GOPATH/linux-s390x:$PATH \
+&& mkdir -p $GOPATH/src/k8s.io \
+&& cd $GOPATH/src/k8s.io \
+&& git clone https://github.com/kubernetes/helm.git \
+&& cd helm \
+&& git checkout v2.7.2 \
+&& cd $GOPATH/src/k8s.io/helm \
+&& make bootstrap build \
+&& sed -i '63s/amd64/s390x/' $GOPATH/src/k8s.io/helm/Makefile \
+&& sed -i '15s/alpine:3.3/s390x\/alpine:3.6/' $GOPATH/src/k8s.io/helm/rootfs/Dockerfile
+ENV  PATH=$GOPATH/linux-s390x:$PATH
+ENV PATH=$GOPATH/src/k8s.io/helm/bin:$PATH  \
+HELM_HOST=localhost:44134
 COPY scripts /scripts

 COPY dockerfiles /dockerfiles

```


* Do following changes in `Jemeter ` Dockerfile

_Following changes are needed to build s390x specific jmeter_
```diff --git a/docker/jmeter/Dockerfile b/docker/jmeter/Dockerfile
index ffba14b..ffeec30 100644
--- a/docker/jmeter/Dockerfile
+++ b/docker/jmeter/Dockerfile
@@ -7,14 +7,13 @@
 # US Government Users Restricted Rights - Use, duplication or disclosure
 # restricted by GSA ADP Schedule Contract with IBM Corp.
 #*******************************************************************************
-FROM ibmjava:8-sdk-alpine
-
+FROM ibmjava:8-sdk
 LABEL org.label-schema.name="Microclimate JMeter" org.label-schema.description="Microclimate JMeter Service" \
   org.label-schema.url="https://microclimate-dev2ops.github.io/" \
   org.label-schema.vcs-url="https://github.ibm.com/dev-ex/microclimate-devops" org.label-schema.vendor="IBM"

 # Install wget
-RUN apk --update add wget bash curl
+RUN apt-get update && apt-get install -y  wget bash curl

 RUN mkdir /jmeter
 WORKDIR /jmeter

```
* Modify `docker-compose.yml` as below
```diff --git a/docker-compose.yaml b/docker-compose.yaml
index 769c8f6..cf882ba 100644
--- a/docker-compose.yaml
+++ b/docker-compose.yaml
@@ -30,7 +30,7 @@ services:
       - microclimate-file-watcher
       - microclimate-theia
     ports:
-      - "127.0.0.1:9090:9090"
+      - "9090:9090"
     volumes:
       - /var/run/docker.sock:/var/run/docker.sock
       - ${WORKSPACE_DIRECTORY}:/microclimate-workspace
```

**Files Modified**
```
diff --git a/docker-compose.yaml b/docker-compose.yaml
diff --git a/docker/file-watcher/Dockerfile b/docker/file-watcher/Dockerfile
diff --git a/docker/jmeter/Dockerfile b/docker/jmeter/Dockerfile
diff --git a/docker/portal/Dockerfile b/docker/portal/Dockerfile
diff --git a/docker/theia/Dockerfile b/docker/theia/Dockerfile
diff --git a/docker/theia/start.sh b/docker/theia/start.sh
```