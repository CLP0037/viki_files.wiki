==





#### 利用instsrv.exe 和srvany.exe将exe程序设置为服务 ####

    添加服务
    （1）c:\instsrv.exe CSGWaveRecord c:\srvany.exe
    （2）运行Regedit打开注册表编辑器
    （3）在HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services下，找到刚才添加的CSGWaveRecord
    （4）点击右键，新建一个键，命名为“Parameters”，点击新建的Parameters，并再次新建一个名称为“Application”的子键，数据类型为“REG_SZ”，数值为希望作为服务运行的程序的所在位置
    （5）如果希望做的更加专业，可以在服务下建立一个名为Description的子键，数据类型同样为REG_SZ，数值可以写一些你对这个服务的描述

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

    
    



