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

### Установка и запуск контейнера
Я буду делать без токена
```
docker run -d \
  --name portainer \
  -p 9000:9000 \
  -p 9443:9443 \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v portainer_data:/data \
  --restart unless-stopped \
  portainer/portainer-ce:latest \
  --no-setup-token
```
![](images/docker-images/portainer/portainer1.png)

### Проверяем работу

Заходим по пути http://localhost:9000 и регистрируемся
![](images/docker-images/portainer/portainer2.png)

![](images/docker-images/portainer/portainer3.png)