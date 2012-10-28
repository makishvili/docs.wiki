Редактирование таблицы crontab:
```bash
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
каждые 10 минут
```
*/10 * * * * cd /home/fantom/gizma.ws/htdocs/user/rc/ && php -q /home/fantom/gizma.ws/htdocs/user/rc/cleandb.php
```
Перезапустить от рута
```bash
/etc/init.d/crond restart
```

По мимо `cron` есть ещё комманда `at` которая позволяет заплпнировать комманду на выполнение один раз
```bash
touch 1.txt | at 10:00
```
