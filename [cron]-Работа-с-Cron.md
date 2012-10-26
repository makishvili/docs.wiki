Редактирование таблицы crontab:
```
crontab -e
```

запуск каждый день в 03:00
```
0 3 * * * root cd php /var/www/htdocs/;php index.php > /dev/null 2>&1
```

запуск каждst 5 минут
```
*/5 * * * * root cd php /var/www/htdocs/;php index.php > /dev/null 2>&1
```


# Перезапустить от рута
```
/etc/init.d/crond restart
```