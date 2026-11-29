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

### Устанавливаем и запускаем контейнер
```
docker run -d \
  --name my-postgres \
  -p 5432:5432 \
  -e POSTGRES_PASSWORD=mysecretpassword \
  postgres:alpine
```
![](/images/postgresql/postgresql1.png)

Пароль `mysecretpassword`

Подключаемся к базе данных
```
docker exec -it my-postgres psql -U postgres
```
![](/images/postgresql/postgresql2.png)

Проверяем работоспособность
![](/images/postgresql/postgresql3.png)