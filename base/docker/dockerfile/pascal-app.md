### Создаем структуру и файлы
```
mkdir -p pascal-app && touch pascal-app/Dockerfile pascal-app/hello.pas && cd pascal-app
```

Редактируем hello.pas
```
program Hello;
begin
  Writeln('Hello from Pascal in Docker! 🐳');
end.
```

Редактируем Dockerfile
```
# Используем готовый образ с Free Pascal
FROM primeimages/freepascal:3.2.2
WORKDIR /app
# Копируем исходный код
COPY hello.pas .
# Компилируем
RUN fpc hello.pas
# Запускаем
CMD ["./hello"]
```

![](/images/dockerfile/pascal-app/pascal-app1.png)

### Собираем контейнер

```
docker build -t pascal-app .
```

![](/images/dockerfile/pascal-app/pascal-app2.png)

### Проверяем работу
Запускаем контейнер
```
docker run --rm pascal-app
```

![](/images/dockerfile/pascal-app/pascal-app3.png)