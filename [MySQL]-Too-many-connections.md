Посмотреть лог на предмет этой ошибки:
```
grep 'Too many connections' /var/log/mysqld.log | more
```

Если появляется ошибка `Too many connections` то надо увеличить max_connections
```
vi /etc/my.cnf
```
там добавляем:
```
[mysqld]
max_connections = 300
thread_cache_size = 301
```

Чтобы посмотреть переменные в mysql
```
mysql -uroot -p
SHOW VARIABLES LIKE 'max_conn%';
```

