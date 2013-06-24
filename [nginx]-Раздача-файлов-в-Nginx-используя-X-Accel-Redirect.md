Nginx-у можно отдать ссылку на файл чтобы тот его отдал. Ссылка передаётся через заголовок `X-Accel-Redirect`
```php
header("X-Accel-Redirect: " . $path);
```
Путь к файлу должен быть относительно `document_root`

Полезные ссылки на эту тему:
* [Nginx/php - фиксация скачиваний через X-Accel-Redirect](http://user.su/Nginx/php_-_фиксация_скачиваний_через_X-Accel-Redirect)
* [Nginx, post_action. Как раздавать файлы по уникальному URL и отмечать окончание скачивания](http://abarmotik.livejournal.com/7496.html)
* Вопрос на хабра [nginx и раздача файлов](http://habrahabr.ru/qa/15571/)
* [Настройка контролируемых скачиваний в Nginx](http://vds-admin.ru/nginx/kontroliruemye-skachivaniya-v-nginx)
* Запрос в гугле по ["X-Accel-Redirect"](http://www.google.ru/search?client=opera&q=X-Accel-Redirect&sourceid=opera&ie=utf-8&oe=utf-8&channel=suggest)