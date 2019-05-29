


###  Android 设备的CPU类型(通常称为”ABIs”)  ###

早期的Android系统几乎只支持ARMv5的CPU架构，你知道现在它支持多少种吗？7种！

Android系统目前支持以下七种不同的CPU架构：ARMv5，ARMv7 (从2010年起)，x86 (从2011年起)，MIPS (从2012年起)，ARMv8，MIPS64和x86_64 (从2014年起)，每一种都关联着一个相应的ABI。

应用程序二进制接口（Application Binary Interface）定义了二进制文件（尤其是.so文件）如何运行在相应的系统平台上，从使用的指令集，内存对齐到可用的系统函数库。在Android系统上，每一个CPU架构对应一个ABI：armeabi，armeabi-v7a，x86，mips，arm64-v8a，mips64，x86_64。

    armeabiv-v7a: 第7代及以上的 ARM 处理器。2011年15月以后的生产的大部分Android设备都使用它.
    arm64-v8a: 第8代、64位ARM处理器，很少设备，三星 Galaxy S6是其中之一。
    armeabi: 第5代、第6代的ARM处理器，早期的手机用的比较多。
    x86: 平板、模拟器用得比较多。
    x86_64: 64位的平板。

###  关于Android的.so文件  ###










###  关于Android APP的测试  ###

选用机型参数：
手机型号：Redmi Note7
Android版本：9



