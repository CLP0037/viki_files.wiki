### QtCreator+OpenCV+CMake ###

1.确保Qtcreator + MinGW环境已安装（以Qt12.2.2+mingw73_64为例）

2.确保CMake已安装（以cmake-3.13.0-rc3-win64-x64为例）

3.OpenCV-2.4.9.exe下载解压至D:\OpenCV_2.4.9自动创建 "opencv"文件夹，在 "opencv"同级目录创建"opencv_bin"文件夹

4.设置PATH环境变量：C:\Qt\Qt5.12.2\Tools\mingw730_64\bin，以确保编译时能链接到MinGW编译器

5.启动cmake-gui.exe

        （1）Where is the source code:  D:/OpenCV_2.4.9/opencv/sources
        （2）Where to build the binaries:  D:/OpenCV_2.4.9/opencv_bin
        （3）点击configure配置编译器：
            选择MinGW Makefiles和Specify native compilers，然后next
            Field C is for gcc.exe：  C:Qt\Qt5.12.2\Tools\mingw730_64\bin\gcc.exe
            Field C++ is for g++.exe:  C:Qt\Qt5.12.2\Tools\mingw730_64\bin\g++.exe
            Field fortran为空，点击finish
        （4）click configure +窗体内红色显示修改：
             WITH_QT选中
             WITH_TBB, WITH_IPP, WITH_CUDA不选中
             CMAKE_BUILD_TYPE选择Debug
             Qt5Concurrent_DIR：  C:/Qt/Qt5.12.2/5.12.2/mingw73_64/lib/cmake/Qt5Concurrent
             Qt5Concurrent_DIR：  C:/Qt/Qt5.12.2/5.12.2/mingw73_64/lib/cmake/Qt5Core
             Qt5Concurrent_DIR：  C:/Qt/Qt5.12.2/5.12.2/mingw73_64/lib/cmake/Qt5Gui
             Qt5Concurrent_DIR：  C:/Qt/Qt5.12.2/5.12.2/mingw73_64/lib/cmake/Qt5OpenGL
             Qt5Concurrent_DIR：  C:/Qt/Qt5.12.2/5.12.2/mingw73_64/lib/cmake/Qt5Test
             Qt5Concurrent_DIR：  C:/Qt/Qt5.12.2/5.12.2/mingw73_64/lib/cmake/Qt5Widgets
        （5）运行Generate

  6.命令行窗体切换至路径D:/OpenCV_2.4.9/opencv_bin，运行mingw32-make  



### Python+OpenCV ###

  以管理员身份运行cmd或PowerShell。依次输入以下命令：

     pip install --upgrade setuptools
     pip install numpy Matplotlib
     pip install opencv-python