## Git 설정

깃은 working directory, staging area, .git directory 세 가지로 구성
working directory에는 untracked, tracked, tracked에는 unmodified, modified로 구성


```bash
git config --list
git config --global core.editor "code --wait"
git config --global -e

git config --global user.name "your name"
git config --global user.email "seelab@seelab.com"
```
Windows와 Mac/Linux 사이 line feed(\r\n) 호환성
Windows는 `true`, Mac/Linux는 `input`

```bash
git config --global core.autocrlf true
git config --global core.autocrlf input
```

```bash
git init
git status
git status -s
```

```bash
git diff
git diff --staged

git config --global -e

[difftool "vscode"]
    cmd = code --wait  --diff $LOCAL $REMOTE

git difftool
```


```bash
git add hello.txt
git add *.json
git status
```

```bash
git rm --cached <file>
git rm --cached *
```

```bash
echo *.pth > .gitignore
git rm -r --cached .
```

```bash
git commit -m "first commit"
git commit -a -m "second commit"
git log
```

# Branch

`GitHub` 마스터에서 `Fork` 후 작업

```bash
# 주소확인
git remote -v

# 마스터 Repository url
git remote add upstream <url>

git remote -v
git fetch upstream
git checkout master

git merge upstream/master
git status

git add .
git commit -m "<comment>"
git push

request git pull
```

https://youtu.be/Z9dvM7qgN9s
https://milooy.wordpress.com/2017/06/21/working-together-with-github-tutorial/
