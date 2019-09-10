    CPU占用率奇高原因：
        1、在paintEvent中调用update函数，造成无限循环 
        2、频繁刷新数据 
        3、复杂的浮点运算 
        4、死循环 
        5、paintEvent里操作太多


QML

大部分都在显存里的，如果设备没独显的话，就跑到内存里

考虑使用Item作为根元素而不是Rectangle，以避免多次绘制背景（使用Item作为根元素，因为它没有视觉外观）

如果您有一个固定长度的简单列表，您可以尝试使用Flickable+Column+Repeater来优化性能，而不是使用QML的ListView。虽然创建列表会慢一些，但是列表滚动会更流畅

您应该只在真正需要的时候启用裁剪clip功能。默认clip值为false。
