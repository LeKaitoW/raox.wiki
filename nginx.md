[Русская документация](http://nginx.org/ru/), [список директив](http://nginx.org/ru/docs/dirindex.html)

Установка
```
sudo apt-get install nginx
```
Сразу после установки можно открыть браузер и вбить http://127.0.0.1. Должна открыться страница с приветом от nginx. Теперь попробуем настроить конфиг для вывода своей статической страницы.

```
echo "<h1>Hi</h1>" | sudo tee /usr/share/nginx/html/static.html > /dev/null
echo "server {
    root /usr/share/nginx/html;

    location / {
    }
}" | sudo tee /etc/nginx/sites-available/my_server.conf > /dev/null
sudo ln -s /etc/nginx/sites-available/my_server.conf /etc/nginx/sites-enabled/my_server.conf
sudo rm /etc/nginx/sites-enabled/default
sudo service nginx reload
```
В браузере вбиваем http://127.0.0.1/static.html. Должно появиться `Hi`. Измените содержимое `/usr/share/nginx/html/static.html`, обновите браузер, поздравляю. Можете заделать себе сайт-визитку на чистом html.
