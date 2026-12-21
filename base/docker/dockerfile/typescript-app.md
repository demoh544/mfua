### Создаем структуру и файлы
```
mkdir -p my-ts-app/src && touch my-ts-app/Dockerfile my-ts-app/package.json my-ts-app/tsconfig.json my-ts-app/.dockerignore my-ts-app/src/index.ts && cd my-ts-app
```

Редактируем src/index.ts
```
const greet = (name: string): void => {
    console.log(`Hello, ${name}! Welcome to TypeScript in Docker! 🐳`);
};
greet('Developer');
```

Редактируем package.json
```
{
  "name": "my-ts-app",
  "version": "1.0.0",
  "main": "dist/index.js",
  "scripts": {
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "devDependencies": {
    "typescript": "^5.0.0"
  }
}
```

Редактируем tsconfig.json
```
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

Редактируем .dockerignore
```
node_modules
dist
.git
.env
*.log
```

Редактируем Dockerfile
```
# ---- Этап 1: Сборка и компиляция TypeScript ----
FROM node:20-alpine AS builder
WORKDIR /app
# Копируем файлы с зависимостями
COPY package*.json tsconfig.json ./
# Устанавливаем ВСЕ зависимости (включая TypeScript и dev-зависимости)
# Используем npm install, так как package-lock.json может отсутствовать
RUN npm install
# Копируем исходный код
COPY src ./src
# Компилируем TypeScript в JavaScript
RUN npm run build
# ---- Этап 2: Финальный образ для запуска ----
FROM node:20-alpine AS runner
WORKDIR /app
# Копируем только готовый JavaScript-код и production-зависимости
# (dev-зависимости, включая TypeScript, уже не нужны)
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package*.json ./
# Устанавливаем только production-зависимости (без dev)
RUN npm install --omit=dev
# Создаём непривилегированного пользователя для безопасности
USER node
# Указываем порт (если ваше приложение — веб-сервер)
EXPOSE 3000
# Запускаем скомпилированное приложение
CMD ["node", "dist/index.js"]
```

![](/images/dockerfile/typescript-app/typescript-app1.png)

![](/images/dockerfile/typescript-app/typescript-app2.png)

### Собираем контейнер

```
docker build -t my-ts-app .
```

![](/images/dockerfile/typescript-app/typescript-app3.png)

### Проверяем работу
Запускаем контейнер
```
docker run -it --rm my-ts-app
```

![](/images/dockerfile/typescript-app/typescript-app4.png)