Welcome to the linuxLearning wiki!
#   Linux 常用命令

---

[TOC]

---

##	教学目标

*	文件命名规则
*	文件处理命令：权限，i节点，软硬链接的区别及特点，文件的创建，删除，拷贝，剪切，查看
*	权限管理命令：文件目录的 rwx 含义，修改权限，属主，属组，默认权限查看及设置
*	文件搜索命令：命令路径，find，快速查找locate，grep
*	帮助命令：	man，help，info
*	压缩解压缩命令：.gz,.tar.gz,.zip,.bz2, 压缩命令的特点
*	网络通信命令：ping，ifconfig，wall，write
*	shell应用技巧：命令补齐，历史记录，快捷键，别名，输入输出重定向，管道，命令替换符，命令链接符

##	练习内容

*	权限练习
*	软硬链接文件练习
*	find 查找练习
*	命令技巧练习

##   预备知识

---

###  文件命名规则

1.  文件名字符长度任意 （最大不逾255），所有字符平权合法（除了 /）
>   *注：win 系统文件名是 8.3 规则*
2.  尽量避免使用如下特殊符号
    + 空格符[SPACE]，制表符[TAB] : 命令，选项，参数以空格区分，若以空格符等作名会造成混淆。比如文件名 a b 代表一个文件，或是两个文件
    + 退格键[Backspace]
    + @,#,$,&,(,)，- ： 同理，在 linux 中会有这些字符参与的命令，选项与参数，为避免混淆最好不用

3.  避免使用 . 开头的普通文件名 ： 因为 . 开头的文件名代表隐藏文件
4.  大小写敏感，因为继承于C的特性，而 win 系统是不敏感的 
  
### 命令格式

命令格式 ：  
:   ***COMMAND [-OPTION]...[PARAMETER]...***

说明： 

1.  选项[OPTION]是操作的方式，参数[PARAMETER]是操作的对象
2.  短选项可以合并在一起使用
3.  普通用户 /bin , /usr/bin  
    超级用户 /sbin , /usr/sbin  
    应用程序 PATH/bin , PATH/sbin
    

### 命令类型

+   文件处理命令
+   权限管理命令
+   文件搜索命令
+   压缩解压命令
+   网络通信命令
+   系统关机命令
+   SHELL应用技巧
+   帮助命令

---

##  文件处理命令

---
### 文件查看与浏览
### 软链接与硬链接
        
    ln -s [SRC] [DES]   软链接 
    ln [SRC] [DES]  硬链接
    
说明：
      
*   软链接是一个符号链接，相当与一个快捷方式
*   软链接文件的大小是其名字的字符数，时间值是创建时间
*   软链接的权限 rwxrwxrwx，取决于实际链接的文件权限
*   硬链接相当于 cp -p加上同步更新的作用，可用于备份，硬链接的文件属性与源文件同
*   如果源文件被删除，软连接即失效，但是硬链接会继续存在，并且与源文件一致
*   软链接可以跨文件系统，而硬链接是不允许的
*   ***对软链接的权限修改，会导致源文件的权限修改，软链接自身权限不会改变***
*	不能对目录创建硬链接
*	创建硬链接会增加inode引用计数,对文件创建符号链接不会.

---

##  权限管理命令

---

### 改变文件的权限属性

    chmod [{ugo}{+-=}{rwx}] FILE|DIR
    chmod [421] FILE|DIR
        
### 文件与目录的权限

代表字母|r|w|x
---|---|---|---
权限|可读|可写|可执行
文件|查看文件的内容|修改文件的内容|执行文件
文件权限命令|cat,more,less|echo,vi|
目录|列出该目录中文件的列表可以创建|删除目录中的文件|切换进入目录
目录权限命令|ls|touch,mkdir,rm|cd
    
>  *注： 对于目录来说, r,x 通常是同时出现的。可以ls但不能进入目录，或者可以进入目录，却不能ls都是非常不可以思议的！*
    
### 改变文件或目录的属主

    chown USER FILE|DIR
        
### 改变文件或目录的属组

    chgrp GRP FILE|DIR
        
### 默认权限查询更改

    umask   查询默认权限,以用户权限掩码表示
    umask -S    查询默认权限，直观表达
    umask 027   修改默认权限
        
    
默认权限|目录|文件
--|--|--
普通用户|775|664
root用户|755|644
 
---

##  文件搜索命令

---

### 查看命令路径

    which COMMAND
    whereis COMMAND
        
说明：
    
*   which 不仅能找到命令绝对路径本身，还有对应命令别名记录
*   whereis 除显示命令绝对路径本身，还会显示命令相应的帮助文档

### 文件搜索命令

    find PATH [EXPRESSION]
    
    OPTION：
    -type [f|l|d]
    -name NAME  NAME是绝对匹配搜索的，win系统下会搜索所有包括名字中包含init的文件
    -inum INODE 查找i节点
    -size {+|-}SIZE  大小512Byte/Block
    -user USER  查找属主USER的文件
	-perm [4755]	查找权限位4755的文件	
    
    -ctime  -cmin {+|-}TIME   文件的属性/元文件被修改过的时间
    -atime  -amin {+|-}TIME   文件被浏览访问的时间
    -mtime  -mmin {+|-}TIME   文件内容被修改过的时间
    
    OPERATER:
    -a  逻辑与   -o  逻辑或
    -exec COMMAND {} \; 执行链接符
    -ok COMMAND {} \;   同上，但确认
	
>	*注:*
>	*{}	表 find 查询的结果*
>	*\\	转义符，符号命令使用本身的含义*
>	*；	结果*

例：如何删除/etc下有奇奇怪怪名字的文件

    ls -li
    find /etc -inum 234 -exec rm {} \;
    
### 按指定关键词搜索系统目录文件数据库

	locate [OPTION]...[PATTERN]

说明：

*	locate 是从系统目录文件数据库中搜索指定关键词的文件或目录
*	find 是在指定目录下实实在在地查找文件或目录
*	find 中可以查到的文件，可能在 locate 中无法搜索到，盖因系统的数据库暂未自动更新所故

###	更新目录文件数据库

	updatedb

说明：

*	执行权限 root
*	所在路径 /usr/bin/updatedb

###	按指定关键字符串搜索并输出文件中的相应行

	grep [OPTION]...[PATTERN] [FILE]...

说明：

---

##	帮助命令

---

###	查看命令或配置文件帮助，用户手册

	man [] [COMMAND|CONFIG]

说明：

*	man 不仅可以查询命令帮助，还可以查找配置文件帮助
*	man 优先查看命令帮助，自1->9逐一寻找，止于找到的第一个相应帮助内容

###	获得在线帮助指令

	info COMMAND

###	获得帮助索引的简短说明信息

	whatis 
	apropos [FILE]	相当于 man -k，查看manual page中与关键词匹配的所有文件相关信息，不是绝对匹配

说明：

*	均需建立相关帮助的索引数据库，故也是需要及时更新
*	若命令发生错误，便是 whatis database 未有建立
*	用 `makewhatis` 更新 whatisdb

###	查看 shell 内置命令的帮助

	help
	help SHELL_BUILDIN

说明：

*	如果 man  shell 的内置命令，有时会出现一大堆的命令列表，而非内置命令的帮助信息，这时可以判断为shell——buildin

---

##	压缩解压缩命令

---

###	GNU zip

	gzip FILE ---> File.gz

	gunzip FILE.gz
	gzip -d FILE.gz

说明：
*	只能压缩文件，不能压缩目录
*	不保留源文件

###	目录打包成文件命令

	tar [OPTION] DIR|FILE ... --> .tar|.tar.gz

	-c	产生 .tar 打包文件
	-r	追加内容到包 eg: tar -rf DIR.tar DIR
	-u	更新内容到包 eg: tar -uf DIR.tar FILES
	-v	显示详细信息
	-f	指定压缩后的文件名 eg: tar -f DIR.tar DIR
	-z	打包同时压缩 --> .tar.gz
	--exclude	排除不要打包的目录

*注：DIR.tar 是一个打包文件，不是目录*

***tar 打包的特性:默认保持文件属性***

例：将目录 testdir 打包成 newdir.tar.gz

	Solution1.	tar -cvfz newdir.tar.gz testdir
	Solution2.	tar -cvf newdir.tar testdir; gzip newdir.tar

###	解包命令

	tar [OPTION] FILE.tar|FILE.tar.gz

	-x	解包 .tar 文件
	-v	
	-f  指定解压的文件 eg: -f FILE.tar|FILE.tar.gz	
	-C	指定解压路径	*默认还原到打包的源目录*
	-t	查看打包文件
	-z	解压缩

例：将压缩打包文件 DIR.tar.gz 解包成 DIR

	Solution1.	tar -zxvf DIR.tar.gz 
	Solution2.	gunzip DIR.tar.gz; tar -xvf DIR.tar

例: 从指定压缩目录中取出特点文件

	tar -zxvf DIR.tar.gz FILE_NAME

***注: 	FILE_NAME 前面不能带`/`

### zip

	zip FILE.zip FILE
	zip -r DIR.zip DIR

	unzip FILE.zip|DIR.zip

说明：

*	.zip 默认 win 和 linux 通用格式
*	zip 不仅压缩文件，也压缩目录	
*	压缩信息中会提示压缩比
*	压缩后会保留源文件

###	bzip2

	bzip2 [OPTION] DIR
	-k	保留压缩前的源文件/目录

	bunzip2 DIR.bz2
	-k	保留解压缩前的原压缩文件

说明：

*	gzip 的升级版
*	压缩比惊人
*	除了 -k，特性与用法同 gzip

---

##	网络通信命令

---

###	网络消息命令

	wall [MESSAGE]	向所有用户广播
	write USER 	向某用户发送消息

说明：

*	均为实时在线消息

###	测试网络连通

	ping [OPTION] IP

	-c	ping 的次数
	-s  ICMP包调节大小，最大不超过65507

说明：

*	ping 成功，不代表网络没有问题， 还需要关注 time 和 packet loss
*	ping 不通对方 IP，ping 自己的 IP 能通，不是本机 IP 设置问题，可能是网络连接，对方连接，网络设置等问题
*	以上都 ping 不通，ping 回环地址127.0.0.1，证明本机TCP/IP 安装没有问题
*	ping 不通，不代表网络不通，尤其注意！

###	查询或更改网路设置信息

	ifconfig 网卡名 IP

	ifconfig
	-a	查询所有网卡信息

---

##	系统关机命令

---

###	关机命令

	shutdown 

	-h now	立即关机

###	重启命令

	reboot

---

##	Shell 应用技巧

---

###	命令/文件名补全

`TAB`	补全命令或文件名
`TAB` `TAB`	打印全部相关命令或文件名

> *注：若是 centos 直接在命令提示符后键入`TAB` `TAB`，那么会显示已经安装的所有命令

###	命令历史

	history

### Shell 快捷键

`Ctrl` + `l`	清屏键，相当于clear
`Ctrl` + `u`	清除光标前所有字符

###	命令别名

	alias NAME="COMMAND"
	alias	查询别名
	unalias	取消别名设置

###	输入输出重定向

	COMMAND > COVER_FILE
	COMMAND >> APPEND_FILE	重定向追加
	COMMAND 2> ERRFILE

	COMMAND < EXIST_FILE

文件描述符
：	

shell 对每个进程预先设定0，1，2，分别对应STDIN，STDOUT,STDERR

###	管道

管道：
:	将一个命令的输出传送给另一个命令，作为另一个命令的输入

	COMMAND1|COMMAND2|COMMAND3|...|COMMANDn

###	命令替换符

命令替换：
:	将一个命令的输出作为另一个命令的参数

	COMMAND1 `COMMAND2`

###	命令连接符

	COMMAND1；COMMAND2	间隔各命令，并按顺序依次执行
	COMMAND1 && COMMAND2	命令1执行成功，方执行命令2；命令1失败，不执行命令2
	COMMAND1 || COMMAND2	命令1执行成功，不执行命令2；命令1失败，方执行命令2

#	文件系统管理

---

[TOC]

---

##	文件系统构成

###重要的FHS结构:

*	/proc	虚拟文件系统,存在于当前内存镜像
*	/lib	存放系统程序运行所需的共享库
*	/lost+found	缺省状态为空,存放系统出错的检查结果
*	/tmp	权限2777
*	/etc	系统配置文件,**最优先备份的目录**
*	/var	存放邮件,日志,计划任务(../spool/cron,../spool/atd,../spool/at)
*	/usr	存放所有命令,库,手册,**重要*,*相当庞大*,类似于c:\windows
	*	/usr/local	第三方程序
*	/boot	存放内核,镜像,grub,单独划分128M即可

###	文件系统管理命令

####	查看分区信息

	df [OPTION]...[FILE|DIR]

	-h	
	-m	以 MB 字节显示

####	查看文件,目录大小

	du [OPTION] FILE|DIR

	-s	查看目录真实大小

####	检测修复文件系统

	fsck [OPTION]	Unix 系统
	e2fsck	只在linux 系统

***注: 单用户模式下执行***

####	判断文件类型

	file FILE
	
---

##	设备挂载

####	光盘挂载,卸载

	mount /dev/cdrom /mnt/cdrom
	umount /mnt/cdrom
	eject

***注: 卸载时不可在挂载目录里***

---

##	分区与格式化原理

###	划分区

1.	硬件检测
		
		demsg|grep sdb 
		fdisk -l /dev/sdb
              
2.	分区

		fdisk /dev/sdb

		m	帮助 -->
		p	显示分区表
		n	添加新分区
		t	改变分区文件类型
		w	保存退出
		q	不保存退出
		d	删除分区

	`n` -->
		p	主分区
		e	扩展分区
	
	`p` --> 填大小有两种方式,计算柱面值(1 cylinder = 8MB)或者`+1024MB`

	`t` --> `L`	显示所有文件格式类型:
	*	82 swap
	*	83 ext3
	*	84
	
3.	重启系统

### 创建文件系统

	mkfs [OPTION] DEV_NAME
	mkfs.ext3	相当mkfs -t ext3 /dev/sdb

	-b	block-size 1024|2048|4096 Bytes

### 尝试挂载

	mount Dev_Name /mnt/MOUNT_POINT
	df -h	检测挂载结果

### 自动加载配置文件

存放位置:	/etc/fstab

	<file system> <mount point>   <type>  <options>       <dump>  <pass>
	UUID=06ajkb77a /               ext4    errors=remount-ro 0       1
	/var/swap/swapfile	swap	swap	defaults	0 0
	
	文件或物理分区名		挂载点		文件系统类型	缺省设置	引导时检测	检测顺序(0|1|2)

案例:
	/dev/sdb	/mnt/sdb	ext4	defaults	0	2
	LABEL=apache	/web	ext3	defaults	0	2

案例:创建一个内存文件 file.swap,并且配置自动挂载

	mkdir /var/swap
	chmod 700 /var/swap	授权只有 root 可以访问

	dd if=/dev/zero of=/var/swap/file.swap bs=1024 count=65536	在 /var/swap 内创建固定大小的fileSwap

	***注:	bs	指定输出数据块大小,也可以`1024K`***
	***注:	count	指定输出数据块数目***

	mkswap /var/swap/file.swap	
	free -m	以MB 形式来查 swap 空间
	swapon /var/swap/file.swap	启用 file.swap 
	free
	swapoff /var/swap/file.swap	关闭 file.swap

	配置信息:
	/var/swap/file.swap	swap	swap	defaults	0	0

###	磁盘配额

磁盘配额指定的对象:
-[ ] mary / /test 100MB ?
-[x] mary / 70MB /test 30MB ?

1.	自动挂载及配额参数
	vi /etc/fstab

	/dev/sdb		/web		ext4	defaults,usrquota 0	2

2.	建立配额数据库 --> aquota.user; aquota.group

	quotacheck	[OPTION]... [MOUNT POINT]

	-a   扫描在/etc/fstab文件里，有加入quota设置的分区。
	-d   详细显示指令执行过程，便于排错或了解程序执行的情形。
    -g   扫描磁盘空间时，计算每个群组识别码所占用的目录和文件数目。
    -R   排除根目录所在的分区。
    -u   扫描磁盘空间时，计算每个用户识别码所占用的目录和文件数目。
    -v   显示指令执行过程。

***注:磁盘配额程序对于每个分区的磁盘配额是独立跟踪的,而不论它们是否处于同一个磁盘内***

3.	重新挂载文件系统

	mount -o remount MOUNT_POINT

4.	启动配额功能
	
	quotaon
	quotaoff

5.	设置用户配额

	edquota USER --> 配置文件
	edquota -g GRP
	edquota -t 	设置宽限期

6.	磁盘配置文件
*	软限制
*	硬限制
*	宽限期(缺省7天)

7.	检查配置情况
	quota 
	#repquota [OPTION] FILESYSTEM

	-a	针对所有文件系统
	FILESYSTEM:	可以是硬件名或挂载点表示

#	Shell 编程

---

[TOC]

---
##	预备知识

1.	\#!/bin/bash
2.	\# 注释行信息,尤其是起头和结尾处
3. 	命令与语法结构

##	Shell 编程语法

###	变量

变量:
:	代表每个取值的符号名

分类:

*	临时变量
shell程序内部定义,仅限于定义它的程序,对其他程序不可见. 
	*	用户自定义变量
	*	位置变量
*	永久变量
不会随shell脚本结束而消失

变量命名:

*	字母,下划线开头
*	字母,数字,下划线序列组成
*	区分大小写,习惯大写
*	长度无限制

变量定义赋值:
*	变量名=变量值	**`=`两边无空格**
*	变量名=`命令名`
*	变量名=$变量名2

***注: 包含多个字的变量,必须用引号括起,单引号不转换,双引号转换***

变量名操作:

	set
	unset 变量名

位置变量:$0 $1 $n(1-9)
特殊变量:$*,$?,$!,$#,$$

###	常用命令

1.	read 变量名	键盘读入数据,赋值变量
2.	sh -x 变量名	产生执行过程的运行
3.	expr 整数型变量	对整数型变量算数计算 **注:双目运算符两侧有空格**
4.	test 测试条件	变量测试语句,测试变量是否相等,为空,文件类型等
	test str1=str2
	test str1	测试字符串是否不为空
	test -n str	测试字符串是否不为空
	test -z str	测试字符串是否为空	简写:[-z str]
5.	控制结构语句

exit 语句

	exit 0

if 语句
	if []
	then 
		....
	else	#嵌套使用 else if,可以写成 elif
		....
	fi

for 语句
	
	for 变量 in 名字列表(以空格相隔)
	do
		命令列表
	done

###	awk 命令

作用:分段提取

	awk -F域分隔符 (缺省空格,冒号) '{COMMAND}' FILE|`COMMAND2`


##	Shell 脚本调试
##	Shell 实例应用





