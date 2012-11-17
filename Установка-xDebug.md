Установка через `pecl install xdebug` не работает, поэтому нужно устанавливать в рчную. Заходим на http://xdebug.org/find-binary.php, копируем вывод phpinfo (`php -i >>phpinfo.txt`) в поле ввода на странице и покажет какой бинарник скачать, куда его положить и что добавить в php.ini

Подсказка по PhpStorm: 
------------------------
Если отладка в сред PhpStorm при помощи `xdebug` не работает, то попробовать поменять в настройках PHP->Debug порт с 9000 на 9001, т.к. порт 9000 может быть занят (у меня например занят php-cgi)

Руководство по [xDebug](http://www.ibm.com/developerworks/ru/library/os-php-xdebug/index.html#configuring)
