The problem is that mac ships with BSD cli tools. The fix is:
```
> brew install findutils
> vim ~/.fzf.zsh
```
Then:
```
:%s/find\ /gfind\ /g
```

Job Done.