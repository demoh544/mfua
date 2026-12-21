### Создаем структуру и файлы

```
mkdir -p simple_flask_app && touch simple_flask_app/app.py simple_flask_app/requirements.txt simple_flask_app/Dockerfile simple_flask_app/.dockerignore && cd simple_flask_app
```

Редактиуем requirements.txt
```
Flask==3.0.0
```

Редактируем Dockerfile

```
# Базовый образ – официальный легковесный Python
FROM python:3.11-slim
# Устанавливаем рабочую директорию внутри контейнера
WORKDIR /app
# Копируем файл с зависимостями сначала (используем кэш слоёв)
COPY requirements.txt .
# Устанавливаем зависимости
RUN pip install --no-cache-dir -r requirements.txt
# Копируем остальные файлы проекта
COPY . .
# Указываем, какой порт будет слушать приложение внутри контейнера
EXPOSE 5000
# Команда для запуска приложения
CMD ["python", "app.py"]
```

Редактируем .dockerignore
```
__pycache__
*.pyc
.git
.env
```

Редактируем app.py
```
from flask import Flask

# Создаём экземпляр приложения
app = Flask(__name__)

# Определяем маршрут для главной страницы
@app.route('/')
def hello():
    return "Hello, Docker! Привет из Flask!"

# Эндпоинт для проверки работоспособности (healthcheck)
@app.route('/health')
def health():
    return {"status": "healthy"}, 200

# Запускаем приложение, если файл выполняется напрямую
if __name__ == '__main__':
    # Важно: слушаем на всех интерфейсах (0.0.0.0), чтобы контейнер был доступен снаружи
    app.run(host='0.0.0.0', port=5000, debug=True)
```

![](/images/dockerfile/flask-python/flask-python1.png)

### Собираем создаем и запускаем контейнер
```
docker build -t my-flask-app .
```

![](/images/dockerfile/flask-python/flask-python2.png)

```
docker run -d --name my-running-app -p 8082:5000 my-flask-app
```

![](/images/dockerfile/flask-python/flask-python3.png)

### Провряем работу
Проверить работу контейнера можно по пути http://localhost:8082

![](/images/dockerfile/flask-python/flask-python4.png)