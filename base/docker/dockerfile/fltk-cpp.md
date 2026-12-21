### Создаем структуру и файлы
```
mkdir -p cpp-fltk && touch cpp-fltk/Dockerfile cpp-fltk/main.cpp cpp-fltk/CMakeLists.txt && cd cpp-fltk
```

Редактируем main.cpp
```
#include <FL/Fl.H>
#include <FL/Fl_Window.H>
#include <FL/Fl_Button.H>

int main(int argc, char **argv) {
    // Создаём окно размером 300x180 пикселей
    Fl_Window *window = new Fl_Window(300, 180, "Привет из Docker!");
    // Создаём кнопку и размещаем её в окне
    Fl_Button *button = new Fl_Button(80, 60, 140, 40, "Нажми меня!");
    // Завершаем добавление виджетов в окно
    window->end();
    // Показываем окно
    window->show(argc, argv);
    // Запускаем главный цикл обработки событий
    return Fl::run();
}
```

Редактируем CMakeLists.txt
```
cmake_minimum_required(VERSION 3.10)
project(FLTKDockerDemo)
set(CMAKE_CXX_STANDARD 11)
# Указываем CMake использовать современные GLVND библиотеки OpenGL
cmake_policy(SET CMP0072 NEW)
find_package(FLTK REQUIRED)
include_directories(${FLTK_INCLUDE_DIRS})
add_executable(fltk_demo main.cpp)
target_link_libraries(fltk_demo ${FLTK_LIBRARIES})
```

Редактрируем Dockerfile
```
FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive
# Устанавливаем все необходимые пакеты
RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    libx11-dev \
    libxft-dev \
    libxext-dev \
    libxinerama-dev \
    libxcursor-dev \
    libxrender-dev \
    libxfixes-dev \
    libgl1-mesa-dev \
    libglu1-mesa-dev \
    pkg-config \
    libfltk1.3-dev \
    fluid \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY main.cpp CMakeLists.txt ./
RUN mkdir build && cd build && \
    cmake .. && \
    make
CMD ["./build/fltk_demo"]
```

![](/images/dockerfile/fltk-cpp/fltk-cpp1.png)

![](/images/dockerfile/fltk-cpp/fltk-cpp2.png)

### Собираем контейнер

```
docker build -t fltk-demo .
```

![](/images/dockerfile/fltk-cpp/fltk-cpp3.png)
### Проверяем работу
Запускаем контейнер 
```
xhost +local:docker
docker run -it --rm \
  -e DISPLAY=$DISPLAY \
  -v /tmp/.X11-unix:/tmp/.X11-unix:rw \
  fltk-demo
```

В моем случае на моей системе отсутсвовует x11 и нужно установить пакет `xorg-xhost` на arch иначе выдает ошибку о несуществующей команде. А также надо включить xwayland в своем окружении

![](/images/dockerfile/fltk-cpp/fltk-cpp4.png)

Для выхода из приложения можно импользовать комбинацию клавиш `ctrl + c` в консоли 

Также можно войти в нутрь контейнера
```
docker run -it --entrypoint bash fltk-demo
```

![](/images/dockerfile/fltk-cpp/fltk-cpp5.png)

Выйти можно командой `exit`