### Останавливаем все контейнеры 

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

### Создаем контейнер

Создаем файл и рабочую дерикторию
```
mkdir HTTPserver && cd HTTPserver && touch test.txt && echo "Hello from HTTP server" > test.txt
```
![](images/docker-images/httpserver/httpserver1.png)

Запускаем контейнер в дериктории
```
docker run -d \
  --name http-server \
  -p 8082:80 \
  -v $(pwd):/usr/share/nginx/html \
  nginx:alpine
```
![](images/docker-images/httpserver/httpserver2.png)

Результат можно проверить по http://localhos8082/text.txt

![](images/docker-images/httpserver/httpserver3.png)