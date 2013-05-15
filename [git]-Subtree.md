Добавляем модуль
```
git remote add utils path/to/utils
git subtree add -P lib/utils --squash -m "Add lib/utils" utils master
```

Сделать pull модуля
```
git subtree pull --squash -P lib/utils utils master
```

Сделать push. 

Чтото меняем в lib/utils, коммитим в основной проект в ветку master. Затем делаем.
```
git subtree push -P lib/utils utils master
git mergetool
git commit
```


```
git config --global mergetool.keepBackup false
```