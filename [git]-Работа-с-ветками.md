## Связывание веток
##### Отправить локальную ветку в удалённый репозиторий 
```
git push origin feature # связь между ними не создаётся
git push -u origin feature # -u - привязать локальную ветку к удалённой
```
##### Выкачиваем и отслеживаем ветку из удалённого репозитория
```
 git checkout --track origin/feature
 git checkout --track -b my-feature origin/_feature # имя локальной ветки делаем my-feature
```
##### Cвязать существующую локальную ветку с существующей удаленной:
```
git branch --set-upstream feature origin/feature
```

## Создание/Удаление/Редактирование веток
##### Создать новую ветку и переключится на неё
```
git branch feature
```
##### Переключится на ветку
```
git checkout feature
```
##### Создать новую ветку, переключится на неё и перенести в неё все не закомитеные текущие изменения
```
git checkout -b new_branch
```

##### Удаляем ветку
```
git branch -d feature # В локальном репозитории
git push origin :feature # В удалённом репозитории
```
##### Переименовать текущую ветку:
```
git branch -m new_name
git branch -M new_name (-M позволяет проигнорировать, что new_name уже есть, перекрывает её)
```
##### Переименовать любой бранч:
```
git branch -m current_name new_name
```

## Работа с индексом
##### Добавить всё в индекс
```
git add .
```
##### Удалить файл из индекса, оставив его при этом в вашем рабочем каталоге.
```
git rm --cached file_or_dir
```

## Работа с удалёнными репозиоториями
##### Просмотр удалённых репозиториев
```
git remote -v
git remote show origin
```
##### Добавление
```
git remote add origin git://github.com/paulboone/ticgit.git
```
##### Переименовать
```
git remote rename origin neworigin
```
##### Удалить
```
git remote rm origin
```

