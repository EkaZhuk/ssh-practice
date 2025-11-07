# Практическая работа по SSH

## Выполненные кейсы

### Кейс 1: Установка и настройка SSH-сервера
- Установлен SSH-сервер: `sudo apt install openssh-server`
- Сервер запущен: `sudo systemctl status ssh` (статус: active running)
- Настроен автозапуск: `sudo systemctl enable ssh`

### Кейс 2: Подключение к удаленному серверу  
- Определен IP-адрес сервера: `ip addr show`
- Выполнено подключение: `ssh cat@192.168.1.1`
- Подключение успешно проверено командами `whoami`, `pwd`, `hostname`

### Кейс 3: Копирование файлов с помощью SCP 
- Создан тестовый файл и скопирован на сервер: `scp test_scp_file.txt cat@192.168.1.1:/home/cat/`
- Файл скопирован обратно: `scp cat@192.168.1.1:/home/cat/server_file.txt downloaded_server_file.txt`
- Копирование проверено в обоих направлениях

### Кейс 4: Работа с ключами SSH 
- Сгенерирована пара ключей: `ssh-keygen -t rsa -b 4096 -C "cat@virtualbox"`
- Публичный ключ скопирован на сервер: `ssh-copy-id -i ~/.ssh/id_rsa.pub cat@192.168.1.1`
- Настроен безпарольный доступ
- Проверено подключение без пароля

## Скриншоты выполнения
### Кейс 1
![Общий статус системы](screenshots/k1_status.png)
![Проверка порта](screenshots/k1_port.png)

### Кейс 2
![Процесс подключения по SSH](screenshots/k2_connect.png)
![Успешное подключение и проверка](screenshots/k2_check.png)

### Кейс 3
![Полный процесс SCP копирования](screenshots/k3_scp.png)

### Кейс 4
![Генерация ключей](screenshots/k4_generate.png)
![Копирование ключа на сервер и подключение](screenshots/k4_keys.png)