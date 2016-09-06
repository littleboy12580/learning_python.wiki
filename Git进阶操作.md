## 合并提交
```linux
git rebase -i HEAD~3     #表示将最新的前3次提交合并在一起
```
使用上述命令后出现界面，将界面里的pick除第一个以外都改为squash
## 撤销提交
```linux
git reset --hard commit_id    #将本地库退回至给的id号那时候的状态
```
## 应用提交
```linux
git cherry-pick commit_id    #将某个id号的提交应用到当前分支
```