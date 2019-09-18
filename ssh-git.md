* **ssh-keygen -t rsa -b 4096 -C "your_email@example.com"** - создание ключа
* **eval $(ssh-agent -s)** - убедиться, что ssh-agent запущен
* **ssh-add ~/.ssh/id_rsa** - добавить свой закрытый ключ SSH в ssh-agent
* **cat ~/.ssh/id_rsa.pub** - вывести публичный ключ в консоль