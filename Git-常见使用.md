1. 自动补全

curl https://raw.github.com/git/git/master/contrib/completion/git-completion.bash -o ~/.git-completion.bash

add bellow to .bashrc

if [ -f ~/.git-completion.bash ]; then
   . ~/.git-completion.bash
fi

2. 忽略文件
.gitignore

3.log
git log --oneline
git log --graph
git log --all

4.察看和检回reset hard之前的提交
git reflog

5. 部分提交

git add -p
支持 y,暂存块 e 手动编辑块  d退出或跳转到下一个文件 s分割块

6. 合并提交
git rebase -i HEAD~2

7. pull&push
git pull origin 
git push origin HEAD:branch