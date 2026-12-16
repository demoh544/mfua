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

### Устанавливаем контейнер
Устанавливаем образ alt linux
```
docker pull alt:sisyphus
```
![](/images/alt_linux/alt_linux1.png)

Запускаем контейнер и заходим в него
```
docker run -ti --rm --name alt alt:sisyphus /bin/bash
```
![](/images/alt_linux/alt_linux2.png)

Обновляемся и устанавливаем `fastfetch`
```
apt-get update && apt-get install fastfetch
```
![](/images/alt_linux/alt_linux3.png)

### Проверяем работу контейнера
```
fastfetch
```
![](/images/alt_linux/alt_linux4.png)

Для выхода можно использовать команду `exit`