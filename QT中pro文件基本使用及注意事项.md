### 基本说明 ###


qtcreator.pro: Qt Creator 的 qmake 项目文件。

qtcreator.pri: Qt Creator 项目需要使用的通用配置，该文件一般会被 include 到大部分 pro 文件


### pro文件中常用宏变量及内置函数 ###

    qmake提供很多功能强大的内置函数和变量，为动态编译项目提供了便利。

##### 基本使用 #####

    PWD：当前路径
    CONFIG：用于指定工程配置和编译器选项，通常取debug，release，dll等值，也可以自定义选项值， CONFIG变量的每个选项都可以用于条件判断
    DESTDIR: 用于指明编译的目标文件的输出路径。 当需要根据不同的平台设置不同的输出路径时，可以使用下面的方法   
         win32{
         DESTDIR = ../../Lib/WIN32
         }
         unix{
          DESTDIR = ../../Lib/unix
         }
    TARGET：目标名称。不包括后缀名。后缀名会根据 TEMPLATE ，平台 自动增加。
    TEMPLATE：项目模板，一般在创建时QtCreator会自动帮你写入对应的参数
         app - 建立一个应用程序的makefile。这是默认值，所以如果模板没有被指定，这个将被使用。
         lib - 建立一个库的makefile。
         vcapp - 建立一个应用程序的Visual Studio项目文件。
         vclib - 建立一个库的Visual Studio项目文件。
         subdirs - 这是一个特殊的模板，它可以创建一个能够进入特定目录并且为一个项目文件生成makefile并且为它调用make的makefile。
    HEADERS：应用程序中的所有头文件的列表。
    SOURCES：应用程序中的所有源文件的列表。
    FORMS：应用程序中的所有.ui文件（由Qt设计器生成）的列表。
    LEXSOURCES：应用程序中的所有lex源文件的列表。
    YACCSOURCES：应用程序中的所有yacc源文件的列表。
    DEPENDPATH：应用程序所依赖的搜索路径。
    VPATH：寻找补充文件的搜索路径。
    RC_FILE：只有Windows需要：应用程序的资源文件。
    RES_FILE：只有Windows需要：应用程序所要连接的资源文件。


##### 编译版本  debug|release #####

    win32:CONFIG(release, debug|release): {
        
    }
    else:win32:CONFIG(debug, debug|release): {
        
    }
    else:unix:{
        
    }

##### QT版本 QT_VERSION #####

    equals(QT_VERSION, 5.12.2){
    message("version 5.12.2")
    }

    equals(QT_VERSION, 5.9.7){
    message("version 5.9.7")
    }



