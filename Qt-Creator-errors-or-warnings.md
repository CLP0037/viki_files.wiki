



### Qt Creator 无法解析的外部符号 ###

    1.你声明的一个函数，在未实现它的情况下调用了它；
    2.你调用了一个库函数，却没有包含对应的.lib文件。

### error C2001: 常量中有换行符 ###

    这个报错跟代码编码方式有关系
    (QT creator)工具->选项->文件编辑器->行为
        默认编码：UTF-8
        UTF-8 BOM：如果编码是UTF-8则添加


### debug编译时 Cannot retrieve debugging output ###

    Qt Creator的问题，两个IDE同时打开，后打开的会出现这个情况
    解决方案：只打开一个IDE。

### 缺少类型说明符 - 假定为 int。注意: C++ 不支持默认 int ### 

    QT里用新下的版本实现以前跑通的代码，出现类似上边的错误，把新加的文件，用记事本打开再保存一下再运行（natepad查看保存后为UTF8BOM编码格式）

### QT5.0 以上版本qdatetime.h:122: error: C2589: “(”:“::”右边的非法标记 ### 

    报错原因:系统函数与Qt的min函数冲突导致

    解决方案:
    static inline qint64 nullJd() { return std::numeric_limits<qint64>::min(); }
    改为：
    static inline qint64 nullJd() { return (std::numeric_limits<qint64>::min)(); }

### QT creator打开项目后频繁出现"无响应" ### 
    
    （1）找到qt在电脑中的用户数据目录，如win下用户名为a的用户路径：C:\Users\a\AppData\Roaming\QtProject\qtcreator，删除大量的缓存文件
    （2）关闭网易有道词典的“取词”、“划词”功能，与QT冲突






### warning C4100: “***”: 未引用的形参 ### 

去掉警告方法：
     
    （1）以在参数调用对应得函数里面使用： Q_UNUSED （***）

     
    （2）在 .pro文件里面添加 ：QMAKE_CXXFLAGS +=  -Wno-unused-parameter
         windows下会报错：无效的数值参数“/Wno-unused-parameter”
