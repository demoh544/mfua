### Создаем структуру и файлы
```
mkdir -p ruby-app && touch ruby-app/Dockerfile ruby-app/Gemfile ruby-app/app.rb && cd ruby-app
```

Редактируем app.rb
```
require 'httparty'

response = HTTParty.get('https://catfact.ninja/fact')
if response.success?
  fact = response.parsed_response['fact']
  puts "🐱 Случайный факт о котах: #{fact}"
else
  puts "😿 Не удалось получить факт."
end
```

Редактируем Gemfile
```
source 'https://rubygems.org'
gem 'httparty'
```

Редактируем Dockerfile
```
# ---- Базовый образ ----
FROM ruby:3.3-slim
# Устанавливаем необходимые системные пакеты для компиляции нативных гемов
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*
# ---- Установка рабочей директории ----
WORKDIR /app
# ---- Копирование файла с зависимостями и их установка ----
# Копируем только Gemfile (не Gemfile.lock, если его нет)
COPY Gemfile ./
# Устанавливаем зависимости (гемы)
RUN bundle install
# ---- Копирование остального кода приложения ----
COPY . .
# ---- Запуск приложения ----
CMD ["ruby", "app.rb"]
```

![](/images/dockerfile/ruby/ruby1.png)

### Собираем контейнер 

```
docker build -t ruby-app .
```

![](/images/dockerfile/ruby/ruby2.png)
### Проверяем работу
Запускаем контейнер
```
docker run -it --rm ruby-app
```

![](/images/dockerfile/ruby/ruby3.png)