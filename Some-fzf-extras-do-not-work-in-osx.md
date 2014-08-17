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


***

(From @junegunn) @evansimmons-ck Could you be more specific? I don't have any issue without findutils.