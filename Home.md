Welcome to the review-linux wiki!
# Filesystem Hierarchy Standard (FHS)
## FHS 定义出两层规范出来:
   第一层是 / 底下的各个目录应该要放置什么样内容的档案数据,例如 /etc 应该要放置设定档, /bin 与 /sbin 则应该要放置可执行档等等。

   第二层则是针对 /usr 及 /var 这两个目录的次目录来定义的。 例如 /var/log 放置系统登录文件、/usr/share 放置共享数据等等。
## Tips:
   由于 FHS 仅是定义出最上层 (/) 及次层 (/usr, /var) 的目录内容应该要放置的档案数据, 因此,在其它个次目录层级内,就可以随开发者自行来配置了。
![](/home/qiang/图片/2016-07-12 10:28:32屏幕截图.png)

