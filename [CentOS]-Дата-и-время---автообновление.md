Скрипт настройки автообнавления времяни, обновляем пакет с таймзонами

```
# Улучшенный скрипт, вообще ничего не спрашивает, все вроде делает правильно
# Обновляем пакет с таймзонами (там должна быть актуальная московская ТЗ)

yum -y -q install tzdata ntp

# Настраиваем московскую ТЗ

mv -f /etc/localtime ~/localtime.orig
ln -s /usr/share/zoneinfo/Europe/Moscow /etc/localtime

# Корректируем время вручную по одному из серверов
/etc/init.d/ntpd stop
/sbin/ntpdate 0.centos.pool.ntp.org 1.centos.pool.ntp.org 2.centos.pool.ntp.org
/etc/init.d/ntpd start

# Проставляем ntpd в автозапуск (на всякий случай)
/sbin/chkconfig --levels 345 ntpd on

# Устанавливаем и проверяем системное время
/sbin/hwclock --systohc
/sbin/hwclock
```

Чтобы добавить пути в path
```
vi ~/.bashrc
```
и добавить туда 
```
export PATH=$PATH:/usr/sbin:/sbin
```

Посмотреть дату
```
date
```

Установить дату
```
date MMDDhhmmCCYY.ss
```
MM — месяц, DD — день месяца, hh — часы, mm — минуты, CCYY — 4 цифры года, ss — секунды
Например:
```
date 100615352006.30
```
Эта команда установит текущие дату и время на 06 октября 2006 года, 15:35:30.

Ещё:
```
date 102806242012
```

Ссылки:
* [Линукс, Часы и Время](http://ods.com.ua/win/rus/unix/time.html)
