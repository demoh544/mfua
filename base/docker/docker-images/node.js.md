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

### Устанавливаем контейнер
Запускаем Node.js
```
docker run -it --rm node:alpine node
```
![](images/docker-images/node.js/node1.png)

### Работа контейнера
Запускаем в нем скрипт 
```
console.log('Hello from Docker!');
```
![](images/docker-images/node.js/node2.png)

**Выход из консоли не `exit` a `.exit`**

Либо все сразу одной командой
```
docker run --rm node:alpine node -e "console.log('Hello')"
```
![](images/docker-images/node.js/node3.png)