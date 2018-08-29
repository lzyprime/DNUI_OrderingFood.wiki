1、克隆course的wiki
1）点击复制按钮
![输入图片说明](https://images.gitee.com/uploads/images/2018/0829/103438_87b63fcd_1325217.png "QQ截图20180829103405.png")
网址为：https://gitee.com/madp2018002/course.wiki.git
2）在电脑桌面或其他位置，鼠标右键选择 git bash here
输入：git clone https://gitee.com/madp2018002/course.wiki.git
2、克隆自己项目的wiki
1）如果第一次使用wifi，点击创建。
2) 复制wifi地址如https://gitee.com/madp2018002/mytest.wiki.git
3）在git bash上克隆
输入：git clone https://gitee.com/madp2018002/mytest.wiki.git
3、将course.wifi目录里的文件全部复制到自己项目的wifi中，如mytest.wiki中

4、push自己项目的wiki
在git bash中输入如下命令：
1)进入mytest.wifi目录
cd mytest.wifi
2）将当前目录下所有文件添加到本地库
git add .
3）将当前修改提交到本地库
git commit -m "first commit"
4）将本地库的修改推送到远程库（码云）
git push -u origin master

5、维护自己的wifi
![输入图片说明](https://images.gitee.com/uploads/images/2018/0829/104325_c146f20d_1325217.png "QQ截图20180829103405.png")
