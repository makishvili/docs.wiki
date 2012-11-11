Вытаскиваем основную ветку разработки
```
git checkout --track origin/devel
```
Добавление сабмодуля в проект (rsajob/limb.git)
```
git submodule add git@github.com:rsajob/limb.git lib/limb
```
1) Допустим у нас появилось свободное время и мы хотим чтоб наш проект работал с последней версией субмодуля:
 Заходим в директорию субмодуля
```
cd src/vendor/symfony/
```
Обновляем субмодуль
```
git checkout -f (#Отказаться от всех изменений в рабочем каталоге)
```

2) Допустим кто-то хочет развернуть ваш проект в своей локальной директории:
Первым делом клонирует проект
```
git clone ... [your_project.git]
```

Если теперь зайти в директории субмодулей — обнаружим что они пусты. 
Для восстановления целостного проекта нужно клонировать нужные версии субмодулей. 
Переходим в корень проекта и запускаем команду 
```
git submodule update --init
```

Если выдаёт ошибку Clone of 'git@github.com:rsajob/limb.git' into submodule path 'lib/limb' failed
то надо в модулях поменять ссылки на Read-only версию. 

Заемнить ссылку на сабмодуль можно так:

Способ 1: 

В файле `.gitmodules` найти и заменить `url = git@github.com:rsajob/limb.git` на `url = git://github.com/rsajob/limb.git`, а затем выполнить комманду:
```
git submodule sync
```

Способ 2: 
```
git config submodule.lib/limb.url git://github.com/rsajob/limb.git
```


