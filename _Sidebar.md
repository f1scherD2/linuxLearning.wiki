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


