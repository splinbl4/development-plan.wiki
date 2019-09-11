### Docker - основные команды
* **docker ps** – просмотр всех контейнеров
* **docker-compose up --build** – сборка проекта
* **docker stop 988e27da7bdf** - остановка контейнера по его id
* **docker rm 988e27da7bdf** - удаление контейнера по его id
* **docker stop $(docker ps -a -q)** - остановка всех Docker контейнеров
* **docker rm $(docker ps -a -q)** - удаление всех Docker контейнеров
* **docker-compose up -d** - запуск всех контейнеров
* **docker-compose exec php bash** - вход в контейнер
* **docker exec -it container-id /bin/sh** - вход в контейнер
 
* **docker-machine stop default** - остановка докер машины с именем дефолт
* **docker-machine start default** - запуск докер машины с именем дефолт

* **docker images** - список всех локальных Docker-образов
* **docker rmi 'image'** - удалить Docker-образ по IMAGE ID
* **docker rmi -f 'image'** - принудительно удалить Docker-образ
* **docker image prune -a -f** - удалить все неиспользуемые Docker-образы
* **docker rmi -f $(docker images -q)** - принудительно удалить все Docker-образы
