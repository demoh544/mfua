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

### Создаем структуру для проекта
Создаем директорию и скрипт 
```
mkdir python && cd python 
echo "print('Hello from Python in Docker')" > script.py
```
![](/images/python/python1.png)


### Работа контейнера
Запускаем скрипт в контейнере
```
docker run --rm -v "$(pwd)":/app python:alpine python /app/script.py
```
![](/images/python/python2.png)

Или можно запустить интерактивный режим
```
docker run -it --rm python:alpine python
```
![](/images/python/python3.png)

Выйти можно командой `exit` или `quit` 