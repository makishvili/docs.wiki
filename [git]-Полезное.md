
Перенос отдельного коммита из другой ветки (если в eterhack внесено изменение, которое нужно перенести в master): 
```
git checkout master
git cherry-pick COMMIT-ID
```