一、本地项目上传到git。进入文件夹打开cmd命令执行: 
    1. git init   (把目录变成git管理仓库)
    2. git add .  (文件添加到版本库中-添加文件夹下的所有文件)
    3. git commit -m 'first commit' (吧文件提交到仓库，引号内为提交说明) 注意：linux中commit信息单引号，windows为双引号
    4. git remote add origin [你的远程库地址]  (关联到远程仓库)
    5. git branch (查看当前所在分支 *代表所在分支)
    6. git checkout -b  [name]  (创建一个本地分支并切换到新分支)
    7. git pull --rebase origin [name] (获取远程库与本地库同步合并 远程库不为空时)
    8. git push -u origin [name] (将新分支信息推送到github)
    9. git branch -d  (删除本地分支)  git branch -D (强制删除本地分支)
    10.git push origin --delete [name] (远程删除分支)支)