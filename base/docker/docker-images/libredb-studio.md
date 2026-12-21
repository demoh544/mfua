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

### Создание контейнера

При запуске контейнера можно сразу задать пароль и email
```
docker run -d \
  --name libredb-studio \
  -p 3000:3000 \
  -e ADMIN_EMAIL=admin@example.com \
  -e ADMIN_PASSWORD=YourStrongPassword \
  -e JWT_SECRET=your-random-32-char-secret-string \
  ghcr.io/libredb/libredb-studio:latest
```
![](images/docker-images/libredb-studio/libredb-studio1.png)

Работу можно проверить по http://localhost:3000
![](images/docker-images/libredb-studio/libredb-studio2.png)
![](images/docker-images/libredb-studio/libredb-studio3.png)