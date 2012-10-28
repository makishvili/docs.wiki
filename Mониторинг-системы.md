Информация о процессоре
```bash
cat /proc/cpuinfo
```
Состояние оперативной памяти
```bash
free -m
# -m показывать в Mb
```
По трактовке комманды free [тут](http://markelov.blogspot.com/2009/01/binfree.html)

Сколько места на дисках
```bash
df -h
```

Состояние дисков и загрузки процессора
```bash
iostat -x 5
mpstat
```

Текущее состояние OS (сколько времяни запущена, сколько юзеров залогинено)
```
uptime
```

Список процессов
```bash
top
```

Вывести процессы nginx
```bash
ps ax -o pid,ppid,user,%cpu,vsz,wchan,command | egrep '(nginx|PID)'
ps aux | grep yum
```

Убиваем процеес по PID:
```bash
kill PID
```
или если не убивается то 
```bash
kill -9 PID
```
Просмотр сети
```bash
/usr/sbin/tcpdump -n -s 2048 -w - port 80 | strings | egrep -i "^(get|host)"
```

Статья по инструментам монитоинга [тут](http://h30565.www3.hp.com/t5/Feature-Articles/16-Linux-Server-Monitoring-Commands-You-Really-Need-To-Know/ba-p/1936)

Ребут основных процессов
```bash
/etc/init.d/nginx restart
/etc/init.d/php-fpm restart
/etc/init.d/mysqld restart
```

```bash
# Перезапуск всех интерфейсов (или):
service network restart 
/etc/init.d/network restart

# Проверка конфигурации интерфейса:
ifconfig 
# или 
ip a
```

Перезапуск системы
```bash
# Выключение/перезагрузка (the -h option halts the machine, and the -r option reboots)
/sbin/shutdown -h now
/sbin/shutdown -r now
```
