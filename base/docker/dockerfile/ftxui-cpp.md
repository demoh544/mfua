### Создаем структуру и файлы
```
mkdir -p cpp-ftxui && touch cpp-ftxui/Dockerfile cpp-ftxui/main.cpp cpp-ftxui/CMakeLists.txt && cd cpp-ftxui
```

Редактируем main.cpp
```
#include <functional>
#include <iostream>
#include <string>
#include <vector>
#include <ftxui/component/captured_mouse.hpp>
#include <ftxui/component/component.hpp>
#include <ftxui/component/component_options.hpp>
#include <ftxui/component/screen_interactive.hpp>

int main() {
  using namespace ftxui;
  auto screen = ScreenInteractive::TerminalOutput();
  std::vector<std::string> entries = {
      "Файл",
      "Правка",
      "Вид",
      "Справка",
  };
  int selected = 0;
  MenuOption option;
  option.on_enter = screen.ExitLoopClosure();
  auto menu = Menu(&entries, &selected, option);
  screen.Loop(menu);
  std::cout << "Вы выбрали пункт " << selected + 1 << std::endl;
  return 0;
}
```

Редактируем CMakeLists.txt
```
cmake_minimum_required(VERSION 3.10)
project(ftxui_demo)
# Указываем стандарт C++17 (FTXUI требует C++17)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
# Подключаем FetchContent для загрузки FTXUI
include(FetchContent)
FetchContent_Declare(ftxui
  GIT_REPOSITORY https://github.com/ArthurSonzogni/FTXUI.git
  GIT_TAG v5.0.0  # можно использовать последний тег
)
FetchContent_MakeAvailable(ftxui)
# Создаём исполняемый файл
add_executable(ftxui_demo main.cpp)
# Линкуем библиотеки FTXUI
target_link_libraries(ftxui_demo PRIVATE
  ftxui::component
  ftxui::dom
  ftxui::screen
)
```

Редактрируем Dockerfile
```
# ---- Этап 1: сборка ----
FROM ubuntu:22.04 AS build
# Устанавливаем необходимые пакеты для сборки
RUN apt-get update && apt-get install -y \
    build-essential \
    cmake \
    git \
    && rm -rf /var/lib/apt/lists/*
# Создаём рабочую директорию
WORKDIR /app
# Копируем исходники
COPY main.cpp CMakeLists.txt ./
# Собираем проект
RUN mkdir build && cd build && \
    cmake .. && \
    make
# ---- Этап 2: финальный образ ----
FROM ubuntu:22.04
# Устанавливаем только необходимые рантайм-библиотеки
RUN apt-get update && apt-get install -y \
    libstdc++6 \
    && rm -rf /var/lib/apt/lists/*
# Копируем собранный бинарник из этапа сборки
COPY --from=build /app/build/ftxui_demo /usr/local/bin/ftxui_demo
# Запускаем приложение
CMD ["ftxui_demo"]
```

![](/images/dockerfile/ftxui-cpp/ftxui-cpp1.png)

![](/images/dockerfile/ftxui-cpp/ftxui-cpp2.png)

### Собираем контейнер

```
docker build -t ftxui-demo .
```

![](/images/dockerfile/ftxui-cpp/ftxui-cpp3.png)
### Проверяем работу
Запускаем контейнер
```
docker run -it --rm ftxui-demo
```

![](/images/dockerfile/ftxui-cpp/ftxui-cpp4.png)

Также можно войти в нутрь контейнера
```
docker run -it --entrypoint bash ftxui-demo
```

![](/images/dockerfile/ftxui-cpp/ftxui-cpp5.png)

Выйти можно командой `exit`