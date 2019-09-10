CPU占用率奇高原因：
1、在paintEvent中调用update函数，造成无限循环 
2、频繁刷新数据 
3、复杂的浮点运算 
4、死循环 
5、paintEvent里操作太多