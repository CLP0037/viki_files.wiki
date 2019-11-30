
QT实现一些需要权限的对系统的操作（如关机或设置系统时间）：

注意：需要在程序中获取权限；同时运行软件时以管理员权限运行

        添加引用：#include <windows.h>

        添加库：
        #pragma comment(lib,"user32.lib")
        #pragma comment(lib, "advapi32.lib")
        LIBS+=-ladvapi32
        LIBS += -lUser32

以关机为例：

        HANDLE hToken;
        TOKEN_PRIVILEGES tkp;
        //获取进程标志
        if(!OpenProcessToken(GetCurrentProcess(),TOKEN_ADJUST_PRIVILEGES | TOKEN_QUERY,&hToken))
            return false;
        //获取关机特权的LUID 

        LookupPrivilegeValue(NULL,SE_SHUTDOWN_NAME,&tkp.Privileges[0].Luid);
        tkp.PrivilegeCount = 1;
        tkp.Privileges[0].Attributes = SE_PRIVILEGE_ENABLED;
        //获取这个进程的关机特权 

        AdjustTokenPrivileges(hToken,false,&tkp,0,(PTOKEN_PRIVILEGES)NULL,0);
        if(GetLastError() != ERROR_SUCCESS)
             return false;
        //强制关闭计算机
        if(!ExitWindowsEx(EWX_SHUTDOWN | EWX_FORCE,0))
             return false;
