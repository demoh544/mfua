### Создаем структуру и файлы

```
mkdir -p my-website && touch my-website/Dockerfile my-website/index.html && cd my-website
```

Редактикуем index.html
```
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Мой сайт в Docker</title>
</head>
<body>
    <h1>Привет из контейнера! 🐳</h1>
    <p>Здесь может быть любой русский текст.</p>
</body>
</html>
```

И редактируем Dockerfile
```
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

![](/images/dockerfile/nginx-site/nginx-site1.png)

### Собираем создаем и запускаем контейнер
```
docker build -t my-site .
```

![](/images/dockerfile/nginx-site/nginx-site2.png)

```
docker run -d -p 8081:80 --name my-site -v "$(pwd)":/usr/share/nginx/html my-site
```

![](/images/dockerfile/nginx-site/nginx-site3.png)

### Проверяем работу
Проверить работу контейнера можно по адресу http://localhost:8081

![](/images/dockerfile/nginx-site/nginx-site4.png)