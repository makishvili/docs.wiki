Запускаем на том сервере куда надо перенести
```
rsync -rlcpv mylogin@myhost.com:/home/form/remote/dir /home/to/local/dir
```

Подробнее [тут](http://bestblog.name/2009/10/primer-ispolzovaniya-rsync/)

Чтобы ограничить скорость передачи надо использовать `—-bwLimit`:
```
$ rsync -a --bwlimit=256 rsync.test.net::testnetftp/ /frp/mirror
```
Значение `—-bwLimit` задается в килобайтах в секунду;