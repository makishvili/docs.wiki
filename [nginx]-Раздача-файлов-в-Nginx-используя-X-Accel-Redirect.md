Nginx-у можно отдать ссылку на файл чтобы тот его отдал. Ссылка передаётся через заголовок `X-Accel-Redirect`
```php
header("X-Accel-Redirect: " . $path);
```
Путь к файлу доне быть относительно `document_root`

Полезные ссылки на эту тему:
* [Nginx/php - фиксация скачиваний через X-Accel-Redirect](http://user.su/Nginx/php_-_фиксация_скачиваний_через_X-Accel-Redirect)
* [Nginx, post_action. Как раздавать файлы по уникальному URL и отмечать окончание скачивания](http://abarmotik.livejournal.com/7496.html)
* Вопрос на хабра [nginx и раздача файлов](http://habrahabr.ru/qa/15571/)