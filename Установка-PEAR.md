- запускаем `go-pear.bat`
- выбираем `local`
- подтверждаем `yes` `Enter`
- затем всё `Enter... Enter...`
- проверяем, запускаем pear в коммандной строке
- если выдаёт сообщение 
```
PHP_PEAR_PHP_BIN is not set correctly.
```
то меняем в файле pear.bat строку 
```
IF "%PHP_PEAR_PHP_BIN%"=="" SET "PHP_PEAR_PHP_BIN=.\php.exe"
```
на 
```  
IF "%PHP_PEAR_PHP_BIN%"=="" SET "PHP_PEAR_PHP_BIN=D:\Work\tools\web\php_5.3.10\php.exe"
```
- проверяем вызов `pear` (из каталога не где установлен php)
- если всёравно какието ошибки то читаем [доку](http://fkn.ktu10.com/?q=node/462) или ищем в инете решение
