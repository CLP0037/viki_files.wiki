==





#### 利用instsrv.exe 和srvany.exe将exe程序设置为服务 ####

    添加服务
    将instsrv.exe和srvany.exe拷贝到"C:\WINDOWS\system32"目录下（如果是64bit系统，则将其拷贝到C:\WINDOWS\SysWOW64），用instsrv.exe安装srvany.exe，进入dos界面(将以管理员身份运行cmd)
    （1）用instsrv.exe安装srvany.exe（CSGWaveRecord 是自定义的服务的名称，可以根据应用程序名称任意更改）
        C:\WINDOWS\SysWOW64\instsrv.exe CSGWaveRecord C:\WINDOWS\SysWOW64\srvany.exe 
    （2）对srvany.exe进行配置
        运行Regedit打开注册表编辑器(将以管理员身份运行)
        在HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services下，找到刚才添加的服务CSGWaveRecord
        点击右键，新建一项(k)，命名为“Parameters”
        点击新建的Parameters新建字符串值:
        名称 Application 值为要作为服务运行的程序地址。 
        名称 AppDirectory 值为要作为服务运行的程序所在文件夹路径。 
        名称 AppParameters 值为要作为服务运行的程序启动所需要的参数
        如果希望做的更加专业，可以在服务下建立一个名为Description的子键，数据类型同样为REG_SZ，数值可以写一些你对这个服务的描述

    设置服务
    运行中输入“Services.msc”并回车，在列表中找到我们刚添加的服务，双击打开可以做详细的设置
    （1）“General”选项卡
        设置这个服务的运行方式，作为一个服务，有“自动（Automatic）”，“手动（Manual）”和“禁止（Disabled）”三种启动类型
    （2）“Logon”选项卡
        设置以什么身份运行这个服务
    （3）“Recovery”选项卡
        进行恢复设置，可以指定在服务第一次，第二次和第三次出错之后分别采取什么措施
    （4）Dependencies”选项卡
        显示了服务之间的依存关系，可以察看这个服务的运行依赖哪些其它服务，以及还有什么服务依赖于这个服务。

    删除服务
    C:\WINDOWS\SysWOW64\instsrv.exe CSGWaveRecord remove
    
    



