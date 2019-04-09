
## 打开串口调用函数 ##

    HANDLE CreateFile(
    LPCTSTR lpFileName, //指向文件名的指针
    DWORD dwDesiredAccess, //访问模式（写/读）
    DWORD dwShareMode, //共享模式
    LPSECURITY_ATTRIBUTES lpSecurityAttributes, //指向安全属性的指针
    DWORD dwCreationDisposition, //如何创建
    DWORD dwFlagsAndAttributes, //文件属性
    HANDLE hTemplateFile //用于复制文件句柄
    );

示例：

    CreateFile( 
        "\\\\.\\COM10",               //   address   of   name   of   the   communications   device 
        fdwAccess,                    //   access   (read-write)   mode 
        0,                            //   share   mode 
        NULL,                         //   address   of   security   descriptor 
        OPEN_EXISTING,                //   how   to   create 
        0,                            //   file   attributes 
        NULL                          //   handle   of   file   with   attributes   to   copy 
    );


#### 参数说明 ####

参考链接：https://blog.csdn.net/wangshubo1989/article/details/47746317

##### lpFileName ##### 

//指向一个空结尾字符串。该参数指定了用于创建或打开句柄的对象。如果lpFileName的对 象是一个路径，则有一个最大字符数的限制。不能超过常量(MAX_PATH).这个限制指示了CreateFile函数如何解析路径.

************************注意事项***************************
lpFileName是LPCTSTR类型，如果打开串口1，就传值为：“COM1”；按类似方式到COM10及以后的串口号就不能用了，始终不能打开串口，调用CreateFile后，返回的m_hComm为INVALID_HANDLE_VALUE；com10以上,CreateFile的第一个参数要变成\\.\ + COM11，即如果需要打开COM10以上的串口，就需要把第一个参数从原来的“COM10”改为“\\\\.\\COM10”，就能打开成功了；经验证，如果打开COM1的话，也可以使用“\\\\.\\COM1”，所以可以把传入的参数变为"\\\\.\\+Port"。
************************注意事项***************************

 ##### dwDesiredAccess ##### 

//指定对象的访问方式,程序可以获得读访问权,写访问权,读写访问权或者是询问设备("device query") 访问权.

这个参数可以是下列值的任意组合：
 
0 //指定询问访问权.程序可以在不直接访问设备的情况下查询设备的属性. 

GENERIC_READ //指定读访问权.可以从文件中读取数据,并且移动文件指针.可以和GENERIC_WRITE组合成为"读写访问权". 

GENERIC_WRITE //指定写访问权.可以从文件中写入数据,并且移动文件指针.可以和GENERIC_READ组合成为"读写访问权".

 ##### dwShareMode ##### 

//设置位标志指明对象如休共享.如果参数是0, 对象不能够共享. 后续的打开对象的操作将会失败,直到该对象的句柄关闭.

使用一个或多个下列值的组合来共享一个对象：

FILE_SHARE_DELETE //WINDOWS NT:后续的仅仅请求删除访问权的打开操作将会成功.

FILE_SHARE_READ //后续的仅仅请求读访问权的打开操作将会成功.

FILE_SHARE_WRITE //后续的仅仅请求写访问权的打开操作将会成功.

 ##### lpSecurityAttributes ##### 

//指向一个 SECURITY_ATTRIBUTES 结构的指针用于确定如何在子进程中继承这个句柄.如果这个参数是NULL,则该句柄不可继承.

 ##### dwCreationDisposition ##### 

//指定当文件存在或者不存在时如何动作。关于这个参数更多的信息，参考批注部分。这个参数必须是一个或多个下列值：

CREATE_NEW //创建一个新文件. 如果该文件已经存在函数则会失败.

CREATE_ALWAYS //创建一个新文件.如果该文件已经存在,函数将覆盖已存在的文件并清除已存在的文件属性

OPEN_EXISTING //打开一个文件,如果文件不存在函数将会失败.如查你使用CreateFile函数为设备装载控制台.请查看批注中的"为什么使用

OPEN_EXISTING标志"的部分.

OPEN_ALWAYS //如果文件存在,打开文件. 如果文件不存在,并且参数中有CREATE_NEW标志,则创建文件.

TRUNCATE_EXISTING //打开一个文件,每次打开,文件将被截至0字节.调用进程必须用GENERIC_WRITE访问模式打开文件.如果文件不存在则函数就会失败.

 ##### dwFlagsAndatributes ##### 

//为文件指定属性和标志位

该参数可以接收下列属性的任意组合.除非其它所有的文件属性忽略FILE_ATTRIBUTE_NORMAL.

 ##### hTemplateFile ##### 

//为GENERIC_READ访问的模式指定一个句柄到模板文件.模板文件在文件开始创建后提供文件属性和扩展属性.

 ##### 返回值 ##### 

//如果函数成功,返回一个打开的指定文件的句柄.如果指定文件在函数调用前已经存在并且dwCreation参数是CREATE_ALWAYS 或者OPEN_ALWAYS,调用
GetLastError就会返回ERROR_ALREADY_EXISTS(表示函数成功). 如果函数文件在调用前不存在则会返回0.

//如果函数失败,返会值会是INVALID_HANDLE_VALUE. 更多的错误信息可以调用GetLastError来获得.





