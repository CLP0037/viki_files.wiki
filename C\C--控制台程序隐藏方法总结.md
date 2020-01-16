

### 方法1：头文件下添加预处理命令 ###

预处理命令如下：

#pragma comment( linker, "/subsystem:\"windows\" /entry:\"mainCRTStartup\"" ) // 设置连接器选项   隐藏DOS黑窗口

在VC下，连接器对控制台程序设置的入口函数是 mainCRTStartup，mainCRTStartup 再调用你自己编写的 main 函数；

对图形用户界面（GUI）程序设置的入口函数是 WinMainCRTStartup，WinMainCRTStartup 调用你自己写的 WinMain 函数。

具体设置哪个入口点是由连接器的“/subsystem:”选项参数确定的，它告诉操作系统如何运行编译生成的.EXE文件。

可以指定四种方 式：“CONSOLE|WINDOWS|NATIVE|POSIX”

如果这个选项参数的值为“WINDOWS”，则表示该应用程序运行时不需要控制台，有 关连接器参数选项的详细说明请参考 MSDN 库。


经验证，在编译器下运行时仍会出现黑框，但直接运行编译好的exe程序就不会显示黑框了

示例：

        #include<windows.h>//maybe Windows.h

        #pragma comment( linker, "/subsystem:\"windows\" /entry:\"mainCRTStartup\"" ) // 设置入口地址

        int main()
        {
            //do something

            return 0;
        }


### 方法2：使用API函数隐藏自身窗口 ###

说明：使用API函数隐藏自身窗口，在编译器下运行和直接运行exe文件，会有黑框快速闪过的痕迹

示例：

        #include<windows.h>
        int main()
        {
        	HWND hwnd;
        	hwnd=FindWindow("ConsoleWindowClass",NULL);	//处理顶级窗口的类名和窗口名称匹配指定的字符串,不搜索子窗口。
        	if(hwnd)
        	{
        		ShowWindow(hwnd,SW_HIDE);				//设置指定窗口的显示状态
        	}
        	MessageBox(NULL,"Hello","Notice",MB_OK);
        	system("pause");
        	return 0;
        }


### 方法3：写一个引导程序，让引导程序隐藏调用该程序 ###

有很多外部隐藏调用的方法，只要你的知识面足够宽那么解决方法就会足够多，比如，C/C++、C#、Java、Python、Ruby、VB、Delphi等等都可以

示例（C/C++）：

        #include<windows.h>
        int main()
        {
        	WinExec("notepad.exe",SW_HIDE);		//隐藏执行其他程序
        	return 0;
        }

示例（VBScript）：

        set objShell=wscript.createObject("wscript.shell")  
        iReturn=objShell.Run("你的程序.exe", 0, FALSE)  
 
        'Run()
        '第一个参数是你要执行的程序的路径，
        '第二个参数是窗口的形式，0后台运行；1正常运行；2最小化；3最大化；缺省的话表示正常运行
        '第三个参数是表示这个脚本是等待还是继续执行，如果设为了True,脚本就会等待调用的程序退出后再向后执行。