Информация о процессоре
```bash
cat /proc/cpuinfo
```
Состояние оперативной памяти
```
free
```
Состояние дисков (+ загрузка проца)
```
iostat -x 5
```
Список процессов
```
top
```

Вывести процессы nginx
```bash
ps ax -o pid,ppid,user,%cpu,vsz,wchan,command | egrep '(nginx|PID)'
ps aux | grep yum
```

Убиваем процеес по PID:
```
kill PID
```
или если не убивается то 
```
kill -9 PID
```
Просмотр сети
```
/usr/sbin/tcpdump -n -s 2048 -w - port 80 | strings | egrep -i "^(get|host)"
```

