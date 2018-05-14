Welcome to the elephant wiki!

### Git auto stash
```
git config --global pull.rebase true
git config --global rebase.autoStash true
```

### Are your Git operations slow?
http://stackoverflow.com/questions/4485059/git-bash-is-extremely-slow-in-windows-7-x64/24045966#24045966
```
git config --global core.preloadindex true
git config --global core.fscache true
git config --global gc.auto 256
```

### Github in GFW

* hosts
```
151.101.72.249 github.global.ssl.fastly.net
```