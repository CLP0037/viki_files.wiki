=== QT 编译 QFTP ===

    git路径：https://github.com/qt/qtftp.git

    注意事项（msvc）：
        1.进入到解压的qtftp目录，在命令行cmd中输入：D:\Qt\Qt5.12.2\5.12.2\mingw73_32\bin\syncqt.pl -version 5.12.2，
        这样做会产生include头文件目录路劲和版本根据实际QT版本选择
        2.针对msvc，需要将 qtftp.pro中的默认配置
            CONFIG += static
            CONFIG -= shared
        改为
            CONFIG += dll #CONFIG += staticlib
            CONFIG += shared
        这样编译才能同时生成*.dll和*.lib文件
