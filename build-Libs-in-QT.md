=== QT 编译 QFTP ===

    git路径：https://github.com/qt/qtftp.git

    注意事项（msvc）：
        1.进入到解压的qtftp目录，在命令行cmd中输入：D:\Qt\Qt5.12.2\5.12.2\msvc2017\bin\syncqt.pl -version 5.12.2，
        这样做会产生include头文件目录路劲和版本根据实际QT版本选择（前提是已经安装了可以执行.pl的程序 https://pan.baidu.com/s/1IyGA558PT8xAut4pLGUSWQ）
        2.针对msvc，需要将 qtftp.pro中的默认配置
            CONFIG += static
            CONFIG -= shared
        改为
            CONFIG += dll #CONFIG += staticlib
            CONFIG += shared
        这样编译才能同时生成*.dll和*.lib文件
        3.文件拷贝部署
            将Qt5Ftp.dll Qt5Ftpd.dll拷贝到D:\Qt\Qt5.12.2\5.12.2\msvc2017\bin
            将Qt5Ftpd.lib、Qt5Ftp.lib、Qt5Ftpd.prl、Qt5Ftp.prl 拷贝至D:\Qt\Qt5.12.2\5.12.2\msvc2017\lib
            将 qftp.h、qurlinfo.h 拷贝至 D:\Qt\Qt5.12.2\5.12.2\msvc2017\include\QtNetwork，并新建一个名为 QFtp 的文件
            （没有后缀名），然后用本写入 #include "qftp.h"