



#### QDir使用mkpath和mkdir创建路径的区别 ####

mkpath可以创建所有层级的目录，而mkdir仅仅创建一层目录，创建多级目录时会失败。


#### QSettings::value().toString() 读取带英文逗号的文本为空 ####

QSettings::value读取本地 ini 文档有英文逗号的值，qSettings.value("[section]/key").toString()的话读出来就是空, 换成toStringList可以直接成功存储到QStringList 里面






