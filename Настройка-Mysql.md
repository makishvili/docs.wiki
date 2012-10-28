Рестарт сервера
```
/etc/init.d/mysqld restart
```

Kонфиг по умолчанию
```
vi /etc/my.cnf
```

Если появляется ошибка `Too many connections` то надо увеличить 
```
vi /etc/my.cnf

max_connections = 300
thread_cache_size = 301
```
Чтобы посмотреть переменные в mysql
```
mysql -uroot -p

SHOW VARIABLES LIKE 'max_conn%';
```

Посмотреть лог:
```
grep 'Too many connections' /var/log/mysqld.log | more
```

Найти шаблоны конфигураций
```
find . -name 'my*.cnf'
```

тонкая настройка [ссылка](http://awesome-design.com/stati/mysql/nastrojka-mysql-pod-linux.html)