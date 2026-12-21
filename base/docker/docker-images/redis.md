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

### Запускаем контейнер
Устанавливаем и запускаем одной командой 
```
docker run -d --name my-redis -p 6379:6379 redis:alpine
```
![](images/docker-images/redis/redis1.png)

### Работа контейнера
Заходим внутрь
```
docker exec -it my-redis redis-cli
```
![](images/docker-images/redis/redis2.png)

Выйти можно командой `exit`