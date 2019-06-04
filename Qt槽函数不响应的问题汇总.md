




Qt中不跨线程的话，使用自定义的类型使用signal/slot来传递，没有什么问题；线程间使用信号槽，如果自定义的数据类型未进行注册，槽函数可能出现不响应的问题。

        qRegisterMetaType<MyData>("MyData");//自定义数据类型需要进行注册
        connect(thread,SIGNAL(updateSig(MyData)),this,SLOT(updateSlot(MyData)));