sudo apt-get update
sudo DEBIAN_FRONTEND=noninteractive apt-get install -y pkg-config zip g++ zlib1g-dev unzip git vim tar wget automake autoconf libtool make curl maven \
openjdk-11-jdk python-pip python-virtualenv python-numpy swig python-dev libcurl3-dev python-mock python-scipy bzip2 \
glibc* python-sklearn libhdf5-dev patch git patch
sudo chmod 777 /etc/timezone
sudo echo -e "Asia/Kolkata" >> /etc/timezone
sudo pip install future wheel backports.weakref portpicker futures grpc enum34 keras_preprocessing keras_applications h5py 
sudo apt-get install -y libssl-dev


export GRPC_PYTHON_BUILD_SYSTEM_OPENSSL=True
sudo -E pip install grpcio 


export work_dir=$(pwd)

ldd --version


#sudo ln -s /usr/include/locale.h /usr/include/xlocale.h

cd $work_dir
rm -rf bazel 
mkdir bazel && cd bazel
wget https://github.com/bazelbuild/bazel/releases/download/0.24.1/bazel-0.24.1-dist.zip
unzip bazel-0.24.1-dist.zip 
chmod -R +w .

# Memory options 
sed -i '130d' scripts/bootstrap/compile.sh
sed -i '130 i run "${JAVAC}" -J-Xms1g -J-Xmx1g -classpath "${classpath}" -sourcepath "${sourcepath}" \\' scripts/bootstrap/compile.sh

# Apply patch to resolve toolchain issue: 
# https://github.com/bazelbuild/bazel/commit/900d95486e449a3d8994db27b62f5f35da28f3e2

echo '@@ -93,6 +93,7 @@
         "x64_windows|compiler": ":cc-compiler-x64_windows",
         "x64_windows_msvc|compiler": ":cc-compiler-x64_windows_msvc",
         "ppc|compiler": ":cc-compiler-ppc",
+        "s390x|compiler": ":cc-compiler-s390x",
         "k8": ":cc-compiler-local",
         "piii": ":cc-compiler-local",
         "arm": ":cc-compiler-local",
@@ -168,6 +169,34 @@
     toolchain_type = ":toolchain_type",
 )

+cc_toolchain(
+    name = "cc-compiler-s390x",
+    all_files = ":empty",
+    ar_files = ":empty",
+    as_files = ":empty",
+    compiler_files = ":empty",
+    cpu = "s390x",
+    dwp_files = ":empty",
+    linker_files = ":empty",
+    objcopy_files = ":empty",
+    strip_files = ":empty",
+    supports_param_files = 1,
+    toolchain_config = ":local_linux",
+    toolchain_identifier = "local_linux",
+)
+
+toolchain(
+    name = "cc-toolchain-s390x",
+    exec_compatible_with = [
+        "@bazel_tools//platforms:s390x",
+    ],
+    target_compatible_with = [
+        "@bazel_tools//platforms:s390x",
+    ],
+    toolchain = ":cc-compiler-s390x",
+    toolchain_type = ":toolchain_type",
+)
+
 cc_toolchain(
     name = "cc-compiler-armeabi-v7a",
     all_files = ":empty",
' > build.diff

patch tools/cpp/BUILD < build.diff

echo '@@ -192,6 +192,8 @@
         return "arm"
     if result.stdout.strip() in ["aarch64"]:
         return "aarch64"
+    if result.stdout.strip() in ["s390x"]:
+        return "s390x"
     return "k8" if result.stdout.strip() in ["amd64", "x86_64", "x64"] else "piii"

 def is_cc_configure_debug(repository_ctx):
' > lib_cc_configure.diff

patch tools/cpp/lib_cc_configure.bzl < lib_cc_configure.diff

java -version 
export JAVA_HOME=/usr/lib/jvm/java-11-openjdk-s390x
export PATH=$JAVA_HOME/bin:$PATH
java -version 

#bash ./compile.sh
env EXTRA_BAZEL_ARGS="--host_javabase=@local_jdk//:jdk" bash ./compile.sh

export PATH=$PATH:$work_dir/bazel/output/


which bazel
echo $PATH


cd -
cd $work_dir
git clone https://github.com/tensorflow/tensorflow.git
cd tensorflow
git checkout v1.14.0
chmod -R +w .

echo $(pwd)
rm -rf $work_dir/TF_tmp
mkdir $work_dir/TF_tmp
export TEST_TMPDIR=$work_dir/TF_tmp
export TF_NEED_GCP=0
export TF_NEED_HDFS=0
export TF_NEED_CUDA=0
export TF_NEED_MKL=0
export TF_NEED_OPENCL=0
export TF_NEED_VERBS=0
export TF_NEED_S3=0
export TF_NEED_KAFKA=0
export TF_NEED_AWS=0
export TF_ENABLE_XLA=0


yes "" | ./configure


sleep 5s


bazel --host_jvm_args="-Xms5120m" --host_jvm_args="-Xmx5120m" build  --define=tensorflow_mkldnn_contraction_kernel=0 --config=opt //tensorflow/tools/pip_package:build_pip_package

sudo pip install tensorflow_estimator


# Disabling test cases
# Run bazel test command. Double test timeouts to avoid flakes.
bazel --host_jvm_args="-Xms1024m" --host_jvm_args="-Xmx2048m" test --define=tensorflow_mkldnn_contraction_kernel=0 --host_javabase="@local_jdk//:jdk" \
    --test_tag_filters=-gpu,-benchmark-test -k \
  --test_timeout 300,450,1200,3600 --build_tests_only \
  --test_output=errors -- \
  //tensorflow/... -//tensorflow/compiler/... -//tensorflow/lite/... \
  -//tensorflow/core/platform/cloud/... -//tensorflow/contrib/lite/... \
  -//tensorflow/contrib/cloud/... -//tensorflow/java/...
  
  #-//tensorflow/core/platform/s3/... -//tensorflow/core/platform/cloud/... -//tensorflow/contrib/cloud/... || true 

sudo bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_wheel

ls /tmp/tensorflow_wheel