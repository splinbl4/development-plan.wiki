### Docker - основные команды
* **docker ps** – просмотр всех контейнеров
* **docker-compose up --build** – сборка проекта
* **docker stop 988e27da7bdf** - остановка контейнера по его id
* **docker rm 988e27da7bdf** - удаление контейнера по его id
* **docker stop $(docker ps -a -q)** - остановка всех Docker контейнеров
* **docker rm $(docker ps -a -q)** - удаление всех Docker контейнеров
* **docker-compose up -d** - запуск всех контейнеров
* **docker-compose exec php bach** - вход в контейнер
* **docker exec -it <container-id> /bin/sh** - вход в контейнер 
* **docker-machine stop default** - остановка докер машины с именем дефолт
* **docker-machine start default** - запуск докер машины с именем дефолт
