С этим контейнером могут быть проблемы изза блокировок со стороны Российского правительства поэтому я буду импользовать виртуальную частную сеть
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

### Запускаем контейнер 
```
docker run -d -p 158:80 --name speedtest-server adolfintel/speedtest
```
![](/images/speedtest/speedtest1.png)

### Проверяем работу
Заходим по пути http://localhost:158

![](/images/speedtest/speedtest2.png)

![](/images/speedtest/speedtest3.png)