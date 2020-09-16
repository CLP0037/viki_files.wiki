

###  cmake  ###



###  cmake命令  ###


##### option #####

    ption(<option_variable> "help string describing option" [initial value])
    Provide an option for the user to select as ON or OFF. If no initial value is provided, OFF is used.

    注意：option命令和本地是否存在编译缓存的关系很大，如果有关于 option 的改变，那么请你务必清理 CMakeCache.txt 和 CMakeFiles 文件夹；
    还有，请使用标准的 [initial value] 值 ON 或者 OFF。否则有可能设置不生效




