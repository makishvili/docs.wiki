Установка MongoDB
------------------------
1. Скачиваем архив mongodb с [сайта](http://www.mongodb.org/downloads).
2. Распаковываем, например в папку D:\Work\tools\mongodb
3. Для сервера `mongodb` нужна папка `db`, при запуске сервер ищет директории `data/db` или `db` в той же директории, где распаковали. Соответственно, я создал папку 
```
cd D:\Work\tools\mongodb
mkdir db
```

Пробуем запустить через cmd:
```
cd D:\Work\tools\mongodb
bin\mongod.exe —dbpath=D:\Work\tools\mongodb\db\
```

