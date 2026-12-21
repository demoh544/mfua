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
```
docker run -d \
  --name my-mongo \
  -p 27017:27017 \
  mongo:latest
```
![](images/docker-images/mongodb/mongodb1.png)

И подключаемся к нему
```
docker exec -it my-mongo mongosh
```
![](images/docker-images/mongodb/mongodb2.png)

### Работа контейнера
Посмотреть базы данных
```
show dbs
```

Создать и переклбючится на БД
```
use myapp
```

Создаем колекцию и документ
```
db.users.insertOne({ name: "Иван", age: 30, city: "Москва" })
```

Найти документ
```
db.users.find()
```

Найти документ с фильтром
```
db.users.find({ age: { $gt: 25 } })
```

Обновить документ
```
db.users.updateOne({ name: "Иван" }, { $set: { age: 31 } })
```

Посмотреть коллекции
```
show collections
```

![](images/docker-images/mongodb/mongodb3.png)

Выйти из контейнера можно командой `exit`