### Останавливаем контейнеры

```
docker stop $(docker ps -q)
```
![](/images/prune/prune1.png)

И удаляем их
```
docker container prune
```
![](/images/prune/prune2.png) 
![](/images/prune/prune3.png)

### Запускаем контейнер
Устанавливаем и запускаем одной командой 
```
docker run -d --name my-redis -p 6379:6379 redis:alpine
```
![](/images/redis/redis1.png)

### Работа контейнера
Заходим внутрь
```
docker exec -it my-redis redis-cli
```
![](/images/redis/redis2.png)

Выйти можно командой `exit`