



### crontab ###

  这是一种超级简单的方法，经验证，试用于不带界面的程序，带界面的可执行文件不生效

    （1）crontab -e（首次输入会让用户选择文本编辑方式，nano或vim）

    （2）@reboot /home/pi/Desktop/*.sh（编辑文本添加启动程序的脚本）

    （3）sudo reboot重启设备检验自启动脚本是否生效

  另外 crontab出了实现开机自启外，还可以进一步设置定时任务（待验证）

    （1）crontab -e

    （2）添加命令语句
        # .---------------- minute (0 - 59)
        # |  .------------- hour (0 - 23)
        # |  |  .---------- day of month (1 - 31)
        # |  |  |  .------- month (1 - 12) OR jan,feb,mar,apr ...
        # |  |  |  |  .---- day of week (0 - 6) (Sunday=0 or 7) OR sun,mon,tue,wed,thu,fri,sat
        # |  |  |  |  |
        # *  *  *  *  * user-name  command to be executed
        
        例如：
        $30 04 * * * /home/user/test.sh  每天的凌晨4:30运行test.sh脚本
        $30 17 * * 1 /home/user/test.sh  每周的周一17：30执行test.sh脚本
        $*/15 * * * * /home/user/test.sh  每间隔15分钟执行一次test.sh脚本
        $05 09-17 * * * /home/user/test.sh  在9:05 至17:05的范围内，每个钟头的过5分会运行一次，比如10:05、11:05会运行

    说明：cron服务是在/etc/init.d/中注册从而自启的，启动后它会扫描/var/spool/cron 、/etc/cron.d目录和 /etc/anacrontab文件，扫描到的文件中定义了各种定时任务

    crontab命令，后面的tab其实就相当table的缩写，因为系统中的每个用户（包括管理员）都会有一个对应的cron 文件，位于/var/spool/cron/crontabs/ 目录下，因此table可以简单理解为管理这些用户cron文件的表。需要注意的是不要直接修改用户对应的cron文件，而应该使用 crontab -e 命令修改，因为这样修改保存后，它会立即生效








