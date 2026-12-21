### Останавливаем контейнеры
```
docker stop $(docker ps -q)
```
![](images/docker-images/prune/prune1.png)

И удаляем их
```
docker container prune
```
![](images/docker-images/prune/prune2.png)
![](images/docker-images/prune/prune3.png)

### Устанавливаем и запускаем контейнер
Устанавливаем контейнер и запускаем одной командой
```
docker run -d \
  --name my-apache-server \
  -p 8084:80 \
  -v "$(pwd):/usr/local/apache2/htdocs/" \
  httpd:alpine
```
![](images/docker-images/file-server/file-server1.png)

### Проверка работы
Открываем http://localhost:8084

Получилась пустая страница
![](images/docker-images/file-server/file-server2.png)