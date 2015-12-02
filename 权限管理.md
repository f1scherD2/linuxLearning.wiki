#	Linux 权限管理

---

[TOC]

---

##	安全模型
##	文件权限
##	目录权限
##	权限的表示方法--1位8进制数字
##	权限(perm):mode+ownership
###	修改文件权限

1.	操作三类用户的权限: 八进制
	chmod [-R] OCTAL-MODE FILE...
2.	操作指定类别使用者权限
*	类别: u g o a
*	指定一个或多个类别使用者权限?
	chmod ug=MODE
	chmod a=MODE
3.	操作指定类别的使用者指定权限位?
	chmod u+x FILE
	chmod +w FILE	只对u是写
	chmod +x FILE	所有的都是执行
	chmod +r FILE	所有的都是读
4.	参考某文件权限修改
	chmod --reference=PATH/FILE1 FILE2
5.	递归修改权限
	chmod -R g=MODE DIR

###	修改文件所有者身份

	chown [-R] [--reference] USER FILE...
	chown [-R] [--reference] USER:GROUP FILE...
	chown [-R] [--reference] USER.GROUP FILE...	同时改变一个文件的属主,属组
	chown [-R] [--reference] :GROUP FILE... 改变一个文件的属组

***注:reference 的效果是连属主带属组一起改***

###	修改文件所属组

	chgrp [-R] [--reference] USER FILE...

***注:reference 的效果是只改属组,不该属主***

##	权限掩码

root的掩码:022
普通用户掩码:002	**注:只有uid和gid相同的用户才如此,若不同umask同root**

	umask ###

	文件权限:666-umask
	目录权限:777-umask

***注:若文件使用666-umask结果中存在执行权限,则对应的权限会被+1后作为生效的权限***


