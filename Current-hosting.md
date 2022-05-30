# Настройка хостинга для МПМ "Грани Мира"

Пользователь: planescape, домашний каталог /home/planescape.

## Установка веб-клиента

Вебклиент позволит коннектиться к маду прямо из браузера. Это упрощенный вариант клиента [mudjs для мира DreamLand](https://github.com/dreamland-mud/mudjs)

```bash
git clone git@github.com:planescape-mud/mudjs.git
git checkout planescape
```

## Установка websockify

Утилита проксирует соединения между вебсокетом и обычным телнетом. Позволяет использовать вебклиент даже для тех кодовых баз, которые сами не поддерживают веб-сокеты. Ее лучше настроить в виде сервиса.

Выкачать исходники:
```bash
git clone git@github.com:planescape-mud/websockify.git
```

Создать файл `/lib/systemd/system/planescape-websockify.service` с таким содержимым:
```
[Unit]
Description=websockify - provide websockets for Planescape MUD
After=network.target

[Service]
Type=simple
User=planescape
ExecStart=/home/planescape/websockify/run :4321 :4000
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Настроить сервис:
```bash
systemctl enable planescape-websockify.service
systemctl start planescape-websockify.service
```


```


