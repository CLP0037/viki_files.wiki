


### linuxdeployqt 说明 ###

linuxdeployqt 是Linux下的qt打包工具，可以将应用程序使用的资源（如库，图形和插件）复制到二进制运行文件所在的文件夹中。

### linuxdeployqt git源码路径 ###

https://github.com/probonopd/linuxdeployqt.git 

### linuxdeployqt 安装 ###

方法一：直接下载release安装包

        （1）https://github.com/probonopd/linuxdeployqt/releases页面下载linuxdeployqt-6-x86_64.AppImage
        （2）将下载的linuxdeployqt-6-x86_64.AppImage重命名为linuxdeployqt
                sudo mv linuxdeployqt-continuous-x86_64.AppImage linuxdeployqt
        （3）将可执行文件移动至/usr/local/bin文件夹下
                sudo mv ./linuxdeployqt /usr/local/bin
        （4）修改权限
                chmod 777 linuxdeployqt
        （5）查看linuxdelpoyqt 版本
                sudo linuxdelpoyqt --version
        （6）下载patchelf安装包并安装：https://nixos.org/releases/patchelf/patchelf-0.9/patchelf-0.9.tar.gz
                
                下载并且解压文件夹，进入patchelf解压的文件夹后执行如下命令
                ./configure
                make
                sudo make install


方法二：源码编译安装

安装过程可参考：https://github.com/probonopd/linuxdeployqt/blob/master/BUILDING.md

        （1）git clone https://github.com/probonopd/linuxdeployqt.git下载项目源码
        （2）直接在qtcreator中编译或直接敲命令编译
                （若系统版本过高，可参照链接https://www.cnblogs.com/xl2432/p/11124415.html方法对检测版本部分代码注释掉后比编译）
                export PATH=$(readlink -f /tmp/.mount_QtCreator-*-x86_64/*/gcc_64/bin/):$PATH
                cd linuxdeployqt
                qmake
                make
                sudo make install
        （3）编译完成的二进制可执行文件在bin/目录下，为使用方便可将其拷贝至/usr/local/bin/目录
                完成编译和拷贝后使用linuxdeployqt --verision可以查看linuxdeployqt版本信息：
                linuxdeployqt 6 (commit 5195ec1), build <local dev build> built on 2020-03-04 04:25:04 UTC
        （4）安装pathchelf工具
                sudo apt install patchelf


### linuxdeployqt 打包 ###

        （1）将可执行文件及依赖的配置文件、数据库等文件拷贝至单独的文件夹中
        （2）执行linuxdeployqt+可执行文件名进行打包，一般情况下会很顺利的完成，当前目录下会有个Apprun，直接执行它就可以








