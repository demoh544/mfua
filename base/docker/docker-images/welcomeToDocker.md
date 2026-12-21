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
Устанавливает и запускаем одной командой 
```
docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker
```
![](images/docker-images/welcomeToDocker/welcomeToDocker1.png)

Проверяем работу по этому пути http://localhost:8088
![](images/docker-images/welcomeToDocker/welcomeToDocker2.png)