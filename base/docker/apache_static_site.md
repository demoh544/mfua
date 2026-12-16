### Останавливаем контейнеры

```
docker stop $(docker ps -q)
```
![](/images/prune/prune1.png)

И удаляем их
```
docker container prune
```
![](/images/prune/prune2.png) 
![](/images/prune/prune3.png)

### Создаем структуру проэкта и простой файл index.html 
```
cd ~ && mkdir my-site && cd my-site && touch index.html && echo '<h1>Hello Docker!</h1>' > index.html
```
![](/images/apache_static_site/apache_static_site1.png)

### Запускаем apache
Запускать apache нужно именно в папке нашего проэкта, в моем случае `my-site`
![](/images/apache_static_site/apache_static_site2.png)

### Проверяем работу сайта
Можно проверить по пути http://localhost:8081
![](/images/apache_static_site/apache_static_site3.png)