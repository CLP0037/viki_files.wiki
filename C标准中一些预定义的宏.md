打印日志时，对于__FILE__，__LINE__，__func__这样的宏，在调试程序时是很有用的，因为你可以很容易的知道程序运行到了哪个文件的那一行，是哪个函数。

    __PRETTY_FUNCTION __ 获取完整的函数头信息
    （Ubuntu可以调用，但是win+msvc提示 error C2065: “__PRETTY_FUNCTION__”: 未声明的标识符，用__FUCCTION__就可以了）

　   __DATE__ ： 进行预处理的日期（“Mmm dd yyyy”形式的字符串文字） 

　　 __FILE__ ： 代表当前源代码文件名的字符串文字 

　　 __LINE__ ： 代表当前源代码中的行号的整数常量 

　　 __TIME__ ： 源文件编译时间，格式微“hh：mm：ss” 

　　 __func__ 或 __FUNCTION__  ： 当前所在函数名 

示例：

        int main()
    {
        printf( "The file is %s.\n", __FILE__ );
        printf( "The date is %s.\n", __DATE__ );
        printf( "The time is %s.\n", __TIME__ );
        printf( "This is line %d.\n", __LINE__ );
        printf( "This function is %s.\n", __func__ );

         return 0;
    }
    打印信息：
    The file is debug.c.
    The date is Jun  6 2012.
    The time is 09:36:28.
    This is line 15.
    This function is main.







