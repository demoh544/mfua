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

### Установка контейнера
Скачиваем образ
```
docker pull tleemcjr/metasploitable2
```
![](images/docker-images/metasploitable2/metasploitable2-1.png)

 И запускаем и заходим в него как в linux контейнер
 ```
 docker run --name metasploitable2 -it tleemcjr/metasploitable2:latest sh -c "/bin/services.sh && bash"
 ```
![](images/docker-images/metasploitable2/metasploitable2-2.png)
