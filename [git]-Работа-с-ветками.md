##### Отправить локальную ветку в удалённый репозиторий (связь между ними не создаётся):
```
git push origin feature
```
### Отправить локальную ветку feature в удалённый репозиторий и автоматически привязать локальную ветку к удалённой (флаг -u)
``` 
git push -u origin feature
```
### Чтобы привязать уже существующую локальную ветку ветку к удаленной:
```
git branch --set-upstream feature origin/feature
```
### Выкачиваем и отслеживаем ветку из удалённого репозитория
```
 git checkout --track origin/feature
```
или
```
 git checkout --track -b my-branch-name origin/my-branch-name
```
### Удаляем ветку
```
git branch -d feature #В локальном репозитории
git push origin :feature #В удалённом репозитории
```
### Переходим на ветку master
```
 git checkout master
```
### Создать новую ветку и переключится на неё
```
 git branch new_branch 
 git checkout new_branch
```
либо сразу
```
 git checkout -b new_branch
```
### Переименовать текущий бранч:
```
git branch -m new_name
git branch -M new_name (-M позволяет проигнорировать, что new_name уже есть)
```
Переименовать любой бранч:
```
git branch -m current_name new_name
```

### Удалить файл из индекса, оставив его при этом в вашем рабочем каталоге.
```
git rm --casced fole_or_dir
```
