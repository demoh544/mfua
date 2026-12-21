### Создаем структуру и файлы
```
mkdir -p my-node-app && touch my-node-app/Dockerfile my-node-app/package.json my-node-app/app.js my-node-app/.dockerignore && cd my-node-app
```

Редактируем package.json
```
{
  "name": "my-node-app",
  "version": "1.0.0",
  "main": "app.js",
  "dependencies": {
    "express": "^4.18.2"
  }
}
```

Редактируем app.js
```
const express = require('express');
const app = express();
const port = 3000;
app.get('/', (req, res) => {
  res.send('Hello from Node.js in Docker! 🐳');
});
app.listen(port, () => {
  console.log(`App listening at http://localhost:${port}`);
});
```

Создаем и редактируем .dockerignore
```
node_modules
npm-debug.log
.git
.gitignore
README.md
```

Редактируем Dockerfile
```
# ---- Базовый образ для сборки ----
FROM node:20-alpine AS builder
WORKDIR /app
# Копируем файлы описания зависимостей
COPY package*.json ./
# Устанавливаем только production-зависимости (без dev)
RUN npm install --omit=dev
# ---- Финальный образ ----
FROM node:20-alpine
# Создаём непривилегированного пользователя
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001
WORKDIR /app
# Копируем node_modules из этапа builder
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
# Копируем исходный код приложения
COPY --chown=nodejs:nodejs . .
# Переключаемся на непривилегированного пользователя
USER nodejs
# Указываем порт, который слушает приложение
EXPOSE 3000
# Запускаем приложение
CMD ["node", "app.js"]
```

![](/images/dockerfile/node-js-app/node-js-app1.png)

![](/images/dockerfile/node-js-app/node-js-app2.png)


### Собираем контейнер
```
docker build -t my-node-app .
```

![](/images/dockerfile/node-js-app/node-js-app3.png)
### Проверяем работу
Запускаем контейнер
```
docker run -d -p 3000:3000 --name my-node-app my-node-app
```

![](/images/dockerfile/node-js-app/node-js-app4.png)

Для проверки нужно перейди по адресу http://localhost:3000

![](/images/dockerfile/node-js-app/node-js-app5.png)