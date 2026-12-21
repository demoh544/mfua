### Создаем структуру и файлы

```
mkdir -p my-python-app && touch my-python-app/Dockerfile my-python-app/app.py && cd my-python-app
```

Редактируем app.py
```
print("Hello from Python in Docker! 🐍")
```

Редактируем Dockerfile
```
# Используем официальный образ Python 3 (slim-версия для меньшего размера)
FROM python:3-slim
# Устанавливаем рабочую директорию внутри контейнера
WORKDIR /app
# Копируем файл приложения в контейнер
COPY app.py .
# Запускаем приложение
CMD ["python", "app.py"]
```

![](/images/dockerfile/python-app/python-app1.png)

### Собираем создаем и запускаем контейнер
```
docker build -t my-python-app .
```

![](/images/dockerfile/python-app/python-app2.png)

```
docker run --rm my-python-app
```

![](/images/dockerfile/python-app/python-app3.png)