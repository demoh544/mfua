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
Создаем и запускаем одной командой
```
docker run -d \
  --name my-mysql \
  -p 3306:3306 \
  -e MYSQL_ROOT_PASSWORD=rootpassword \
  -e MYSQL_DATABASE=mydb \
  -e MYSQL_USER=user \
  -e MYSQL_PASSWORD=password \
  mysql:8
```
![](images/docker-images/mysql/mysql1.png)

Заходим в базу данных
```
docker exec -it my-mysql mysql -u root -p
```
![](images/docker-images/mysql/mysql2.png)

Пароль нужно ввести тот который вводили при запуске контейнера тоесть `rootpassword`

### Работа контейнера
Проверяем работу командами `SELECT version();` и `sql`
![](images/docker-images/mysql/mysql3.png)

Выйти можно командой `exit`