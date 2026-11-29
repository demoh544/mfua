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
Устанавливаем и заходим
```
docker run -it --rm ubuntu:latest /bin/bash
```
![](/images/ubuntu/ubuntu1.png)

### Работа контейнера
Поскольку это полноценный дистрибутив linux можно здесь делать все что душе угодно, так как это еще и изолированная среда

Для установки программ используется пакетный менеджер `apt`
Обновимся и установим `fastfetch`
```
apt update && apt upgrade && apt install fastfetch
```
![](/images/ubuntu/ubuntu2.png)

Выйти можно командой `exit` 