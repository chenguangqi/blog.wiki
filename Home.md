用另一个ANSI兼容的Common Lisp实现从源码编译SBCL。

SBCL 0.8.13可以使用下面的编译器：
1. SBCL
2. CMU Common Lisp(18e and 19a)
3. OpenMCL 0.14.1
4. CLISP 2.33.2

要编译SBCL，首先将源码解压， 然后确保系统使用的make命令是GNU make，或正确设置GNUMAKE环境变量，
export GNUMAKE=gnumake #for bash / zsh
setenv GNUMAKE=gnumake #for csh / tcsh

接着在你的Common Lisp主机上，调用build脚本，并带有正确的参数。

SBCL：   sh make.sh
CMUCL:  sh make.sh "lisp -batch"
OpenMCL sh make.sh "openmcl --batch"
CLISP:  sh make.sh "clisp"

交叉编译
sh make.sh 'sbcl --userinit /dev/null --sysinit /dev/null'

SBCL构建脚本的说明：
如果你要进行交叉编译，当在目标主机上运行make-config.sh脚本，它会正确的处理这些事情。
要注意的是 --xc-host参数是合适的主机（以及安装有ANSI兼容的Common Lisp），而不是目标主机。

1. 执行 make-config.sh脚本
2. 导入output/prefix.def文件中定义的变量
3. 导入output/build-config文件中定义的变量
4. 设置构建的开始时间到build_started变量中
5. 输出构建的开始时间
6. 输出SBCL_PREFIX和SBCL_XC_HOST变量
7. 对源码进行空白字符的检查

make-host-*.sh脚本是运行在交叉编译的主机上，
make-target-*.sh脚本运行在目标主机上。
对于普通编译，这阶段是在同一台主机上连续完成的，但是如果想要
从一台支持Common Lisp的主机上交叉编译到另一台还不支持Common
Lisp的主机，你可以可以这样做：

拷贝源码到主机和目标主机上。
仔细阅读make-config.sh脚本，在这两台主机上手动的模拟这个脚本
（如，创建target命名的文件链接来标示目标主机架构）

在交叉编译主机上：
   SBCL_XC_HOST=<whatever> sh make-host-1.sh
从交叉编译主机拷贝src/runtime/genesis/*.h到目标主机。

在目标主机上：
  sh make-target-1.sh
从目标主机拷贝src/runtime/sbcl.nm和output/stuff-groveled-from-headers.lisp到
交叉编译主机上。

在交叉编译主机上：
  BCL_XC_HOST=<whatever> sh make-host-2.sh
从交叉编译主机上拷贝output/cold-sbcl.core到目标主机上

在目标主机上：
  sh make-target-2.sh
  sh make-target-contrib.sh

也可以在交叉编译主机和目标主机之间，设置共享文件（NFS, AFS）。
基本的过程与上是一样的，但是不需要来回拷贝文件。

如果在你的交叉编译主机上可以使用rsync，你可以在调用make-config.sh时，
带上参数--host-location=user@host-machine:sbcl目录，那么make-target-*.sh
脚本将负责传输需要的文件。

8. time sh make-host-1.sh
9. time sh make-target-1.sh
10. time sh make-host-2.sh
11. time sh make-target-2.sh
12. time sh make-target-contrib.sh

make.sh脚本中后面的内容，以后再详述。

----------------------------------------------------------

make-config.sh的说明：

1. 设置SBCL_PREFIX变量，在Linux上默认是/usr/local
2. 设置SBCL_XC_HOST="sbcl --disable-debugger --no-userinit --no-sysinit"
3. export SBCL_XC_HOST
4. 处理输入参数
5. 


参数选项的解析和查找依赖，并记录到文件中。其他脚本可以source它，使用其记录的内容。
整理出每个目标主机的依赖。








----------------------------------------------------------
目前看来不能使用NFS，可以试试rsync.

Android：
1. busybox
2. gcc
3. gnu make

交叉编译主机：
1. sbcl