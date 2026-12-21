### Создаем структуру и файлы
```
mkdir -p qt6-docker-app && touch qt6-docker-app/Dockerfile qt6-docker-app/main.cpp qt6-docker-app/CMakeLists.txt && cd qt6-docker-app
```

Редактируем CMakeList.txt
```
cmake_minimum_required(VERSION 3.16)
project(Qt6DockerApp)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_AUTOMOC ON)

find_package(Qt6 REQUIRED COMPONENTS Core Widgets)

add_executable(qt6-app main.cpp)
target_link_libraries(qt6-app Qt6::Core Qt6::Widgets)
```

Редактируем main.cpp
```
#include <QApplication>
#include <QWidget>
#include <QVBoxLayout>
#include <QLabel>
#include <QPushButton>

int main(int argc, char *argv[])
{
    QApplication app(argc, argv);
    // Создаём главное окно
    QWidget window;
    window.setFixedSize(400, 200);
    window.setWindowTitle("Фиксированное окно с кнопкой");
    // Создаём вертикальный layout
    QVBoxLayout *layout = new QVBoxLayout(&window);
    // Добавляем текстовую метку
    QLabel *label = new QLabel("Привет из Docker-контейнера с Qt6!");
    label->setAlignment(Qt::AlignCenter);
    layout->addWidget(label);
    // Добавляем кнопку
    QPushButton *button = new QPushButton("Нажми меня");
    button->setFixedSize(120, 30); // необязательно: фиксированный размер кнопки
    layout->addWidget(button, 0, Qt::AlignCenter); // выравнивание по центру
    // Показываем окно
    window.show();
    return app.exec();
}
```

Редактируем Dockerfile
```
FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive
# Устанавливаем всё необходимое для сборки и запуска Qt6 GUI
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    cmake \
    ninja-build \
    qt6-base-dev \
    qt6-base-dev-tools \
    libgl1-mesa-dev \
    libxkbcommon-x11-0 \
    libxcb-icccm4 \
    libxcb-image0 \
    libxcb-keysyms1 \
    libxcb-randr0 \
    libxcb-render-util0 \
    libxcb-shape0 \
    libxcb-shm0 \
    libxcb-sync1 \
    libxcb-xfixes0 \
    libxcb-xinerama0 \
    libxcb-cursor0 \
    libxcb-xkb1 \
    libxcb-util1 \
    libxkbcommon0 \
    libxkbcommon-x11-0 \
    libxcb-icccm4-dev \
    libxcb-image0-dev \
    libxcb-keysyms1-dev \
    libxcb-randr0-dev \
    libxcb-render-util0-dev \
    libxcb-shape0-dev \
    libxcb-xfixes0-dev \
    libxcb-xinerama0-dev \
    libxcb-cursor-dev \
    libxcb-xkb-dev \
    libxkbcommon-dev \
    libxkbcommon-x11-dev \
    mesa-utils \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY CMakeLists.txt main.cpp ./
RUN cmake -B build -S . -G Ninja && \
    cmake --build build --parallel
ENV QT_QPA_PLATFORM=xcb
CMD ["./build/qt6-app"]
```

![](/images/dockerfile/qt6-cpp/qt6-cpp1.png)

![](/images/dockerfile/qt6-cpp/qt6-cpp2.png)

### Собираем контейнер

```
newgrp docker
docker build -t qt6-app .
```

![](/images/dockerfile/qt6-cpp/qt6-cpp3.png)

### Проверяем работу
Запускаем контейнер
```
docker run -it --rm \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
  qt6-app
```

![](/images/dockerfile/qt6-cpp/qt6-cpp4.png)