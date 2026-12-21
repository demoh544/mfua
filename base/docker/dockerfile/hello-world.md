### Создаем структуру и файл
Создаем структуру
```
mkdir -p hello-world && touch hello-world/Dockerfile && cd hello-world
```

Далее создаем файл `Dockerfile` например в моем случае с помощью `neovim`

![](/images/dockerfile/hello-world/hello-world1.png)

### Создаем контейнер и запускаем
Запускаем билд
```
docker build -t hello-world .
```
![](/images/dockerfile/hello-world/hello-world2.png)

Запускаем сам контейнер
```
docker run --rm hello-world
```
![](/images/dockerfile/hello-world/hello-world3.png)