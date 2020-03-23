

### 修改静态IP ###

#### 修改/etc/network/interfaces文件 ####

     #iface wlan0 inet dhcp
             iface wlan0 inet static
             address 192.168.0.110
             netmask 255.255.255.0
             network 192.168.0.1
             gateway 192.168.0.1
             wpa-conf /etc/wpa_supplicant/wpa_supplicant.conf
     #iface default inet dhcp

     iface eth0 inet static
         address 192.168.0.115
         netmask 255.255.255.0
         network 192.168.0.1
         gateway 192.168.0.1


#### 修改/etc/dhcpcd.conf文件 ####

注意：IP地址后面的24不可忽略

     #网口IP

     interface eth0

     static ip_address=192.168.8.92/24

     static routers=192.168.8.1

     static domain_name_servers=192.168.8.1

     无线IP

     interface wlan0

     static ip_address=192.168.8.222/24

     static routers=192.168.8.1

     static domain_name_servers=192.168.8.1


### 设置树莓派外接屏幕HDMI分辨率 #








