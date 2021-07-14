Welcome to the TEST wiki!
PyCharm git设置

实现目标 代码可以自动进行git上传不用再另外使用其他git工具上传
实现步骤
1.进入pycharm 设置模块点击git设置jinrugit设置页面，首先选择git安装路径，定位到git文件夹下


2.选择下面的四个项目
   1)自动提交到

3.点击应用按钮应用设置

4.切换到GitHub模块点击创建账户

输入账号用户名和密码点击login按钮

出现404问题

需要点击user token按钮使用token方式输入
Token 获取方式如下
1.进入githun网站登录账户点击头像弹出菜单点击设置按钮

2.进入设置页面后点击 Developer settings

3.进入页面后点击Personal access tokens

4.进入后点击New personal access token 然后输入一个名字如test 在下面所有选项前打钩开启相应权限

5.点击创建token

生成token成功
然后回到PyCharm在token输入框输入token

出现头像说明已经连接git

然后可以推送本地项目到版本库
点击vcs菜单选择Git

也可直接在要上传的项目点击右键选择git 会弹出如下提示信息是否添加到git 点击ADD按钮


添加成功后点击右上角提交按钮(对号)

如果出现如下提示信息有可能是目录没有正确配置

点击配置方法File->Setting->Version Control

点击编辑按钮重新编辑git目录

然后重新选择Commit Changes 会弹出提交窗口左侧上部为需要提交的变动代码左下方是输入注释信息的地方可以输入本次修改主要变动内容右侧为git相关选项
Author可以输入注释信息内容，Amend commit

， 修改提交记录，提交前相关操作

底部显示代码变动

点击提交按钮提交本地仓库成功后会有提示信息出现

提交完成可以点击历史查看选择VCS-Git-Show History


提交远程分支
选择git Merge Branches


打tag
tag是git版本库的一个标记，指向某个commit的指针。
tag主要用于发布版本的管理，一个版本发布之后，我们可以为git打上 v.1.0.1 v.1.0.2 ...这样的标签。
tag感觉跟branch有点相似，但是本质上和分工上是不同的：


