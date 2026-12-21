### Создаем структуру и файлы

```
mkdir -p cpp-docker && touch cpp-docker/Dockerfile cpp-docker/hello.cpp && cd cpp-docker
```

Редактируем hello.cpp
```
#include <iostream>
int main() {
    std::cout << "Hello, Docker! from C++" << std::endl;
    return 0;
}
```

Редактируем Dockerfile
```
# ---- Этап 1: сборка ----
FROM gcc:latest AS build
# Устанавливаем рабочую директорию
WORKDIR /app
# Копируем исходный код
COPY hello.cpp .
# Компилируем статически, чтобы не зависеть от динамических библиотек
RUN g++ -static -o hello hello.cpp
# ---- Этап 2: финальный образ ----
FROM alpine:latest
# Копируем скомпилированный бинарник из первого этапа
COPY --from=build /app/hello /usr/local/bin/hello
# Запускаем приложение
CMD ["hello"]
```

![](/images/dockerfile/hello-world-cpp/hello-world-cpp1.png)

### Собираем контейнер

```
docker build -t cpp-hello .
```

![](/images/dockerfile/hello-world-cpp/hello-world-cpp2.png)
### Проверяем работу
Запускаем контейнер
```
docker run --rm cpp-hello
```

![](/images/dockerfile/hello-world-cpp/hello-world-cpp3.png)

Также можно войти в нутрь контейнера
```
docker run -it --entrypoint sh cpp-hello
```

![](/images/dockerfile/hello-world-cpp/hello-world-cpp4.png)

Выйти можно командой `exit`