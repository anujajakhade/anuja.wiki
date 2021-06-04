## Build containerd binaries
```
1. cd $SOURCE_ROOT/go/src/github.com/docker
2. PACKAGE_VERSION="20.10.7"
3. git clone --depth 1 -b 20.10 https://github.com/docker/docker-ce-packaging
4. cd docker-ce-packaging
5. make DOCKER_CLI_REF=v$PACKAGE_VERSION DOCKER_ENGINE_REF=v$PACKAGE_VERSION checkout
```
6. Do the following changes.
```diff
diff --git a/rpm/Makefile b/rpm/Makefile
index b6e18c7..a4abcf7 100644
--- a/rpm/Makefile
+++ b/rpm/Makefile
@@ -29,6 +29,7 @@ endif

 SPECS?=$(addprefix SPECS/, $(SPEC_FILES))
 RPMBUILD_FLAGS?=-ba\
+       --define '_without_btrfs 1' \
        --define '_gitcommit_cli $(CLI_GITCOMMIT)' \
        --define '_gitcommit_engine $(ENGINE_GITCOMMIT)' \
        --define '_release $(word 2,$(GEN_RPM_VER))' \
@@ -44,9 +45,9 @@ RPMBUILD_FLAGS?=-ba\
 RUN_FLAGS=
 RUN?=docker run --rm \
        -e PLATFORM \
-       -v $(CURDIR)/rpmbuild/SOURCES:/root/rpmbuild/SOURCES:ro \
-       -v $(CURDIR)/rpmbuild/$@/RPMS:/root/rpmbuild/RPMS \
-       -v $(CURDIR)/rpmbuild/$@/SRPMS:/root/rpmbuild/SRPMS \
+       -v $(CURDIR)/rpmbuild/SOURCES:/usr/src/packages/SOURCES:ro \
+       -v $(CURDIR)/rpmbuild/$@/RPMS:/usr/src/packages/RPMS \
+       -v $(CURDIR)/rpmbuild/$@/SRPMS:/usr/src/packages/SRPMS \
        $(RUN_FLAGS) \
        rpmbuild-$@/$(ARCH) $(RPMBUILD_FLAGS)

@@ -57,8 +58,9 @@ RHEL_RELEASES ?= rhel-7
 else
 RHEL_RELEASES ?=
 endif
+SLES_RELEASES ?= sles-15

-DISTROS := $(FEDORA_RELEASES) $(CENTOS_RELEASES) $(RHEL_RELEASES)
+DISTROS := $(FEDORA_RELEASES) $(CENTOS_RELEASES) $(RHEL_RELEASES) $(SLES_RELEASES)
 BUNDLES := $(patsubst %,rpmbuild/bundles-ce-%-$(DPKG_ARCH).tar.gz,$(DISTROS))

 .PHONY: help
@@ -86,6 +88,9 @@ centos: $(CENTOS_RELEASES) ## build all centos rpm packages
 .PHONY: rhel
 rhel: $(RHEL_RELEASES) ## build all rhel rpm packages

+.PHONY: sles
+sles: $(SLES_RELEASES) ## build all sles rpm packages
+
 .PHONY: $(DISTROS)
 $(DISTROS): rpmbuild/SOURCES/engine.tgz rpmbuild/SOURCES/cli.tgz rpmbuild/SOURCES/scan-cli-plugin.tgz rpmbuild/SOURCES/docker.service rpmbuild/SOURCES/docker.socket rpmbuild/SOURCES/plugin-installers.tgz
        @echo "== Building packages for $@ =="
diff --git a/rpm/SPECS/docker-ce.spec b/rpm/SPECS/docker-ce.spec
index f4e60b1..ae081d9 100644
--- a/rpm/SPECS/docker-ce.spec
+++ b/rpm/SPECS/docker-ce.spec
@@ -20,11 +20,11 @@ Packager: Docker <support@docker.com>
 Requires: /usr/sbin/groupadd
 Requires: docker-ce-cli
 Requires: docker-ce-rootless-extras
-Requires: container-selinux >= 2:2.74
-Requires: libseccomp >= 2.3
+Requires: container-selinux
+Requires: libseccomp2
 Requires: systemd
 Requires: iptables
-Requires: libcgroup
+Requires: libcgroup-devel
 Requires: containerd.io >= 1.4.1
 Requires: tar
 Requires: xz

```

6. Create a `docker-ce-packaging/rpm/sles-15/Dockerfile` with contents below

```
ARG GO_IMAGE
ARG DISTRO=sles
ARG SUITE=15.2
ARG BUILD_IMAGE=ecos0003:5000/sles:15-sp2

FROM ${GO_IMAGE} AS golang

FROM ${BUILD_IMAGE}
ENV GOPROXY=direct
ENV GO111MODULE=off
ENV GOPATH=/go
ENV PATH $PATH:/usr/local/go/bin:$GOPATH/bin
ENV AUTO_GOPATH 1
ENV DOCKER_BUILDTAGS exclude_graphdriver_btrfs seccomp selinux
ENV RUNC_BUILDTAGS seccomp selinux
ARG DISTRO
ARG SUITE
ENV DISTRO=${DISTRO}
ENV SUITE=${SUITE}
ENV CC=gcc
USER root

# In aarch64 (arm64) images, the altarch repo is specified as repository, but
# failing, so replace the URL.
RUN zypper install -y rpm-build rpmlint pkg-config libsystemd0 systemd-devel selinux-tools wget
RUN zypper install -y cmake device-mapper-devel git glibc-devel-static libseccomp-devel libtool
COPY SPECS /usr/src/packages/SPECS
COPY rpmbuild/SOURCES/ /usr/src/packages/SOURCES/
COPY sles-15/policycoreutils-3.2-1.s390x.rpm /root/
COPY sles-15/checkpolicy-3.2.61.1-1.s390x.rpm /root/
RUN rpm -i /root/policycoreutils-3.2-1.s390x.rpm && rpm -i /root/checkpolicy-3.2.61.1-1.s390x.rpm
RUN wget https://download.opensuse.org/repositories/security:/SELinux/SLE_15_SP2/noarch/selinux-policy-20210419-105.1.noarch.rpm && rpm -i selinux-policy-20210419-105.1.noarch.rpm
RUN wget https://download.opensuse.org/repositories/security:/SELinux/SLE_15_SP2/noarch/selinux-policy-devel-20210419-105.1.noarch.rpm && rpm -i selinux-policy-devel-20210419-105.1.noarch.rpm
RUN  mkdir -p /root/rpmbuild/SPECS/ && cp -r /usr/src/packages/SPECS/* /root/rpmbuild/SPECS/
# TODO change once we support scan-plugin on other architectures
RUN \
  if [ "$(uname -m)" = "x86" ]; then \
    rpmbuild /root/rpmbuild/SPECS/*.spec; \
  else \
     rpmbuild --define '_without_btrfs 1' /usr/src/packages/SPECS/docker-c*.spec; \
  fi

COPY --from=golang /usr/local/go /usr/local/go
WORKDIR /root/rpmbuild
ENTRYPOINT ["/usr/bin/rpmbuild"]
```

```
6.  make VERSION=$PACKAGE_VERSION sles
```