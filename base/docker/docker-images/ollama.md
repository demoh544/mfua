### Останавливаем контейнеры
```
docker stop $(docker ps -q)
```
![](images/docker-images/prune/prune1.png)

И удаляем их
```
docker container prune
```
![](images/docker-images/prune/prune2.png)
![](images/docker-images/prune/prune3.png)

### Устанавливаем и запускаем контейнер

Ollama для меня как финальный босс контейнеров поскольку весит это чудо в сумме 14 гб

Образ весит 4гб перед установкой лучше убедится что есть свободное место и быствый интернет с VPN-ом
```
docker run -d -v ollama_data:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
```
![](images/docker-images/ollama/ollama1.png)


### Работа контейнера
Сама модель весит 9гб поэтому придется подождать 
```
docker exec -it ollama ollama run phi4
```
Также при запуске лучше освободить оперативку, поскольку в перый раз у меня сработал OOM kiler

![](images/docker-images/ollama/ollama2.png)

Выйти можно командой `/exit`