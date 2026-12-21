### Создаем структуру и файлы
```
mkdir -p php-docker/src && touch php-docker/Dockerfile php-docker/src/index.php && cd php-docker
```

Редактируем src/index.php
```
<!DOCTYPE html>
<html>
<head>
    <title>PHP в Docker</title>
    <meta charset="utf-8">
    <style>
        body { font-family: Arial; margin: 40px; line-height: 1.6; }
        .info { background: #f0f0f0; padding: 20px; border-radius: 5px; }
    </style>
</head>
<body>
    <h1>Привет из PHP в Docker! 🐳</h1>
    <div class="info">
        <h3>Информация о PHP:</h3>
        <?php
        echo "<p>Версия PHP: " . phpversion() . "</p>";
        echo "<p>Загруженные расширения: " . implode(', ', get_loaded_extensions()) . "</p>";
        ?>
    </div>
</body>
</html>
```

Редактируем Dockerfile
```
# Используем официальный образ PHP с Apache
FROM php:8.2-apache
# Устанавливаем дополнительные расширения PHP (опционально)
RUN docker-php-ext-install pdo_mysql mysqli
# Копируем исходный код приложения в стандартную директорию Apache
COPY src/ /var/www/html/
# Устанавливаем рабочую директорию
WORKDIR /var/www/html
# Указываем, что контейнер слушает порт 80
EXPOSE 80
# Apache запускается автоматически (CMD уже есть в базовом образе)
```

![](/images/dockerfile/php/php1.png)

### Собираем контейнер

```
docker build -t php-app .
```

![](/images/dockerfile/php/php2.png)
### Проверяем работу
Запускаем контейнер
```
docker run -d -p 8081:80 --name my-php-app php-app
```

![](/images/dockerfile/php/php3.png)

Проверить можно по пути http://localhost:8081

![](/images/dockerfile/php/php4.png)