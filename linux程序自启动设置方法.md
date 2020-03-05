



### crontab ###

  这是一种超级简单的方法，经验证，试用于不带界面的程序，带界面的可执行文件不生效

    （1）$ crontab -e（首次输入会让用户选择文本编辑方式，nano或vim）

    （2）$ @reboot /home/pi/Desktop/*.sh（编辑文本添加启动程序的脚本）

    （3）$ sudo reboot重启设备检验自启动脚本是否生效

  另外 crontab出了实现开机自启外，还可以进一步设置定时任务（待验证）

    （1）$ crontab -e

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


### 通过桌面启动 ###

  经验证，此方法是在加载了桌面后再启动我们自定义的程序，带界面或不带界面的可执行文件均可生效

    （1）/home/pi/.config/目录下新建一个名为 autostart 的文件夹，如果存在直接至步骤（2）
      $ mkdir /home/pi/.config/autostart 

     (2)在 autostart 目录下新建*.desktop(名字任意，但后缀必须是.desktop)
     $ vim /home/pi/.config/autostart/runAPP_HZBSZ.desktop

     文本内容如下：
      
        [Desktop Entry]
        Type=Application
        Name=runApp_HZBSZ 自动启动
        Comment=HZBSZ app anto start
        NoDisplay=true
        Exec=/home/pi/Desktop/runApp_debug.sh
        #NotShowIn=GNOME;KDE;XFCE;
        StartupNotify=false
        Hidden=false
        categories=Development
    
    （3）$ sudo reboot

  注意：这个方法除了依赖桌面之外，如果开启了多个桌面则会导致自定义的程序多次启动。比如系统启动桌面会调用一次testboot.sh脚本，如果再用远程桌面登录到树莓派，脚本会再执行一次。

### ======================待验证====================== ###

### 向rc.local文件添加启动代码 ###

    （1）$ sudo vim /etc/rc.local (修改rc.local文件，文件中语句exit 0之前添加的代码在启动时都会被执行)

    （2）$ su pi -c "exec /home/pi/Desktop/*.sh" （在语句exit 0之前添加）
     说明：su命令是指定在pi用户下执行这条命令，-c 表示执行完这条命令之后恢复原来的用户
     注意：系统启动时在执行这段代码时是使用root用户权限的，如果不指定pi用户，可能会因为权限问题导致脚本执行失败。

    （3）$ sudo reboot

### 将程序作为服务启动 ###

    （1）在/etc/init.d/目录下新建一个服务脚本文件（例如：testboot）
     $ sudo vim /etc/init.d/testboot

        testboot文本内容：

        #!/bin/sh

        #/etc/init.d/testboot

        ### BEGIN INIT INFO

        # Provides:testboot

        # Required-Start:$remote_fs $syslog

        # Required-Stop:$remote_fs $syslog

        # Default-Start:2 3 4 5

        # Default-Stop:0 1 6

        # Short-Description: testboot

        # Description: This service is used to start my applaction

        ### END INIT INFO

        case "$1" in

             start)

             echo "start your app here."

             su pi -c "exec /home/pi/Desktop/*.sh"

             ;;

             stop)

             echo "stop your app here."

             ;;

             *)

             echo "Usage: service testboot start|stop"

             exit 1

             ;;

        esac

        exit 0

    （2）设置脚本可执行权限
     $ sudo chmod 777 /etc/init.d/testboot

    （3）将该脚本作为服务设置开机自动加载
     $ sudo update-rc.d testboot defaults
    
### 使用systemctl设置服务 ###

    （1）在/usr/lib/systemd/system/ 下新建文件testboot.service:（如果目录system不存在，自行创建）
      $ sudo vim /usr/lib/systemd/system/testboot.service

      testboot.service文件内容如下：(这里直接指定启动文件的路径，无法指定到pi用户执行，所以只能在root用户下执行)
        [Unit]

        Description=testboot

        [Service]

        Type=oneshot

        ExecStart=/home/pi/testboot.sh

        [Install]

        WantedBy=multi-user.target

    （2）设置服务自启动：
      $ sudo systemctl enable testboot.service

  注意：这个方法与上一个方法类似都是通过服务启动，所以如果两种方法同时使用要注意不能使用同个服务名。