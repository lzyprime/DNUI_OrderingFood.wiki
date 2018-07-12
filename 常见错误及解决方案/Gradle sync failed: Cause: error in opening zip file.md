 **报错信息** 
Gradle sync failed: Cause: error in opening zip file

 **该问题是怎么引起的？** 
Gradle 版本冲突

 **重现步骤** 
重新安装Android Studio或升级后，无法编译运行。



 **解决方案** 
 1、打开window系统下gradle的目录 C:\Users\neusoft.gradle\wrapper\dists 
 2、删除或替换目录下的所有包 
 3、更新