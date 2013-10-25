Для PHPUnit нужно установить PEAR, как это сделать смотрим [тут](https://github.com/rsajob/docs/wiki/Установка-PEAR)

```
pear update-channels
pear upgrade pear
pear channel-discover pear.phpunit.de
pear channel-discover components.ez.no
pear channel-discover pear.symfony.com
pear install pear.symfony.com/Yaml
```

Подсказка: 
-----------------------
Если при `pear channel-discover` будут ошибка 
```
  PEAR_Config::writeConfigFile fopen('C:\Windows\pear.ini','w') failed (fopen(C:\Windows\pear.ini): failed to open stream: Permission denied)
```
то запустить комманду от имени администратора
```
pear install phpunit/PHPUnit
или
pear install --alldeps pear.phpunit.de/PHPUnit
```

Должна установится PHPUnit версия `3.7.*` или выше. Версии PHPUnit 1 и 2 не катят, они хотят ставится до обновления pear (pear upgrade pear). 
