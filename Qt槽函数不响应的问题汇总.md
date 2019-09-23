


### 未注册导致槽函数不响应 ###

Qt中不跨线程的话，使用自定义的类型使用signal/slot来传递，没有什么问题；线程间使用信号槽，如果自定义的数据类型未进行注册，槽函数可能出现不响应的问题。

        qRegisterMetaType<MyData>("MyData");//自定义数据类型需要进行注册
        connect(thread,SIGNAL(updateSig(MyData)),this,SLOT(updateSlot(MyData)));

总结使用方法如下：

     1、注册位置：在第一次使用此类链接跨线程的signal/slot之前，一般在当前类的构造函数中进行注册；
     2、注册方法：在当前类的顶部包含：#include <QMetaType>，构造函数中加入代码：qRegisterMetaType<MyClass>("Myclass")；
     3、Myclass的引用类型需单独注册：qRegisterMetaType<MyClass>("Myclass&")；

### 参数不匹配导致槽函数不响应 ###

开发过程中信号函数或槽函数参数个数，或参数内容进行了修改，但没有配套修改完全，导致信号函数和槽函数参数内容不匹配，这样触发信号后可能不能正常进入槽函数。