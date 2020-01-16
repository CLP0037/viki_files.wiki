

### 方法1：头文件下添加预处理命令 ###

预处理命令如下：

        #pragma comment( linker, "/subsystem:\"windows\" /entry:\"mainCRTStartup\"" ) // 设置连接器选项   隐藏DOS黑窗口

        在VC下，连接器对控制台程序设置的入口函数是 mainCRTStartup，mainCRTStartup 再调用你自己编写的 main 函数；
        对图形用户界面（GUI）程序设置的入口函数是 WinMainCRTStartup，WinMainCRTStartup 调用你自己写的 WinMain 函数。
        具体设置哪个入口点是由连接器的“/subsystem:”选项参数确定的，它告诉操作系统如何运行编译生成的.EXE文件。
        可以指定四种方 式：“CONSOLE|WINDOWS|NATIVE|POSIX”
        如果这个选项参数的值为“WINDOWS”，则表示该应用程序运行时不需要控制台，有 关连接器参数选项的详细说明请参考 MSDN 库。
