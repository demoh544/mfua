По необходимости сносим старые контейнеры 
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

### Устанавливаем adminer
```
docker run -d \
  --name adminer \
  -p 8084:8080 \
  adminer:latest
```

![](images/docker-images/adminer/adminer1.png)

Можно посмотреть работу по https://localhost:8084/
![](images/docker-images/adminer/adminer2.png)