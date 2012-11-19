Установка сервера MongoDB на Windows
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

Запуск сервера MogoDB как сервис Windows
-----------------------
Для этого нам понадобится обёртка winsw, она позволяет запускать любое консольное приложение Windows как сервис.
[Официальный сайт winsw](http://kenai.com/projects/winsw/pages/Home)

Создаём папку 
```
mkdir D:\Work\tools\mongodb\mongo_service
cd D:\Work\tools\mongodb\mongo_service
```

Скачиваеь `winsw-1.9-bin.exe` с официального сайта либо по прямой [ссылке](https://raw.github.com/rsajob/docs/master/tools/winsw/winsw-1.9-bin.exe). Перемиеновываем `winsw-1.9-bin.exe` в `mongo_service.exe` и ложим его созданную папку `D:\Work\tools\mongodb\mongo_service\mongo_service.exe`

В этой же папке создаём файл `mongo_service.xml` со следующим содержанием
```xml
<service>
  <id>mogodb</id>
  <name>MongoDB</name>
  <description>MongoDB Server</description>
  <executable>D:\Work\tools\mongodb\bin\mongod.exe</executable>
  <logpath>D:\Work\tools\mongodb\mongo_service\</logpath>
  <logmode>roll</logmode>
  <depend></depend>
  <arguments>-dbpath=D:\Work\tools\mongodb\db\ --rest</arguments>
</service>
```

Под админом вызываем:
```
mongo_service.exe install
mongo_service.exe start
```

В случае если сервис не стартанул смотрим ошибки в логе `D:\Work\tools\mongodb\mongo_service\`

Другие комманды работы с winsw:
```
To install a service, run myapp.exe install
To start a service, run myapp.exe start
To stop a service, run myapp.exe stop
To restart a service, run myapp.exe restart
To uninstall a service, run myapp.exe uninstall
```
Доп инфа [тут] (http://kenai.com/projects/winsw/pages/Home)

Установка расширения php_mongo
------------------------
Версия драйвера php для mongo, который вам нужен, зависит от версии компилятора, которым собран php.
Узнать версию компилятора можно, посмотрев вывод `phpinfo()`. Если в строке `Compliler` запись типа `MSVC9 (Visual C++ 2008)`, то и драйвер вам нужен собранный `VC9`, поэтому идём на [github.com/mongodb](https://github.com/mongodb/mongo-php-driver/downloads) и выбираем нужный драйвер, у меня [php_mongo-1.3.0RC2.zip](https://github.com/downloads/mongodb/mongo-php-driver/php_mongo-1.3.0RC2.zip)

Распаковываем архив и выбираем dll, в зависимости от того какой php стоит. Напоминаю что для разработки под Windows лучше ставить php `Thread safe`, подробнее тут. В общем выбираем `php_mongo-1.3.0RC2-5.3-vc9.dll` и копируем уё в `php/ext`

В `php.ini` добавляем:
```
[PHP_MONGO]
extension=php_mongo-1.3.0RC2-5.3-vc9.dll
```
Перезапускаем php и смотрим `phpinfo()`, там должен появится раздел `mongo`

Пример испротзования в PHP
```php
<?php
    $mongo = new Mongo('localhost');
    $database = $mongo -> test;     
    $database -> users -> insert(array('name' => 'Dzhons', 'age'=> '24'));
    $users = $database->users->findOne();
    var_dump($users);
?>
```

Другие примеры можно посмотреть [тут](http://vredniy.ru/2011/08/mongodb-php/)

Установка сервера MongoDB на CentOS 
==================================
Установка самого сервера mongoDB через YUM описана на официальном [сайте](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-redhat-centos-or-fedora-linux/#configure-package-management-system-yum)

Для установки драйвера php можно использовать 
```
yum install php-pecl-mongo
```

Но там может быть не последняя версия. Если хочется поставить последнюю или beta-версию то нудно устанавливать через pecl, но сначала php лучше обновить (у меня без обновления была ошибка phpize, т.к. не был установлен пакет php-devel). Решилось следующим образом:
```
yum --enablerepo=remi update php
yum --enablerepo=remi install php-devel
```

Затем устанавливаем(обновляем) одной из этих команд:
```
pecl install mongo
pecl install mongo

pecl install mongo-beta
pecl upgrade mongo-beta
```

После установки в ручную расширение в `php.ini` не добавляется автоматически. 
Нужно в ручную:
```
# Добавляем файл расширения
echo extension=mongo.so > /etc/php.d/mongo.ini
# Перезапускаем php-fpm
/etc/init.d/php-fpm restart
```


