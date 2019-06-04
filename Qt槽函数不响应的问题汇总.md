




Qt中线程间使用信号槽，如果自定义的数据类型未进行注册，槽函数可能出现不响应的问题。

        qRegisterMetaType<MyData>("MyData");//自定义数据类型需要进行注册
        connect(thread,SIGNAL(updateSig(MyData)),this,SLOT(updateSlot(MyData)));