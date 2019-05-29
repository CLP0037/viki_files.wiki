###  Qt For Android 开发环境配置  ###
     参考链接1： [参考链接1](https://www.cnblogs.com/CLXiao-1029/p/7292094.html)
     参考链接2： [参考链接2](https://blog.csdn.net/wikichan/article/details/77679783)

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





###  Android API级别  ###

####  Android平台版本与API级别  ####
    参考链接：[Android API](https://developer.android.com/about/dashboards/index.html)
    ====链接图片 注意：链接图片时图片名称和图片路径都不能包含中文，否则无法正常显示
![Android_API](images/Android_API.png)

####  指定API级别  ####
    ====QTcreator开发环境指定最低和目标 API 级别
    AndroidManifest.xml 文件介绍了关于您应用的详细信息，并列出了其支持的 Android 版本。具体而言，<uses-sdk> 元素的 minSdkVersion 
    和 targetSdkVersion 属性分别表示您的应用兼容的最低 API 级别和作为您的应用设计和测试目标的最高 API 级别。
![AndroidMainfestxml_config](images/AndroidMainfestxml_config.png)

###  关于Android APP的测试  ###

选用机型参数：
手机型号：Redmi Note7
Android版本：9

####  注意事项  ####
    （1）当你引入一个预编译好的.so文件时，你需要检查它被编译所用的平台版本。多个.so文件引入时，最好保证所有.so来自相同的编译平台版本。


####  踩过的坑  ####
error1:
 
    The value of attribute “name” associated with an element type “item” must not contain the '<' character
    java.io.IOException: Could not parse XML from android/accounts/annotations.xml

    解决参考链接：https://blog.csdn.net/cvStronger/article/details/86235143

error2:

    C:\Qt\Qt5.9.7\5.9.7\android_armv7\src\android\java\res\values\strings.xml:7: Error: "unsupported_android_version" is 
    not translated in "de" (German), "el" (Greek), "es" (Spanish), "et" (Estonian), "fa" (Persian), "fr" (French), "id" 
    (Indonesian), "it" (Italian), "ja" (Japanese), "ms" (Malay), "nb" (Norwegian Bokm氓l), "nl" (Dutch), "pl" (Polish), 
    "pt-BR" (Portuguese: Brazil), "rs", "ru" (Russian), "zh-CN" (Chinese: China), "zh-TW" (Chinese: Taiwan) 
    [MissingTranslation]
    <string name="unsupported_android_version">Unsupported Android version.</string>

     解决参考链接：https://bugreports.qt.io/browse/QTBUG-63952

    This can be fixed with 2 lines of changes in the contained res/values/strings.xml:

    (1)Adding tools namespace:
    <resources>    
    to
    <resources xmlns:tools="http://schemas.android.com/tools">
    (2)Adding ignore MissingTranslation attribute to said string id:
    <string name="unsupported_android_version">Text</string>
    to
    <string name="unsupported_android_version" tools:ignore="MissingTranslation">Text</string>

