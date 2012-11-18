Стать пользователем, дальше все команды от него
```
sudo -u nginx -i
```
но у него должно быть настроено окружение, если этого нет, то просто
```
sudo -u nginx <command>
```

Зайти в bash под пользователем:
```
sudo -u nginx -s
```

Выставить пользователя и группу на папку
```
chown nginx:nginx -R /var/cache/nginx
```

Посмотреть инфу о пользователе
```
# Для текущего пользователя
id

# Для другова пользователя
id nginx

# Информация 
yum install finger
finger nginx
```

Добавление пользователя в систему
```
sudo adduser \
    --system \
    --shell /bin/bash \
    --gecos 'user for running node.js projects' \
    --group \
    --disabled-password \
    --home /home/node \
    node
```