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

Для начала клонируем репозиторий
```
git clone https://github.com/omarluq/doomcr.git && cd doomcr
```

И собираем docker образ
```
docker build -t doomcr:latest .
```
![](images/docker-images/doom/doom1.png)

### Запускаем контейнер
```
docker build -t doomcr:latest .
```
Теперь можно играть в DOOM

#### Упровление 
- `left` - повернуться влево 
- `right` - повернуться вправо
- `up` - идти вперед
- `down` - идти назад
- `space` - стрелять

![](images/docker-images/doom/doom2.png)
![](images/docker-images/doom/doom3.png)