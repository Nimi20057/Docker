
# Шаг 1: Проверка версий Docker и Docker Compose
---
Установлены и доступны:

Docker version 29.1.5, build 0e6fee6

Docker Compose version v5.0.1


<img src="images/1.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 2: Загрузка базового образа Nginx
---
docker pull nginx:1.21.1
Образ успешно загружен:

Идентификатор образа: a05b0cd4fc1

Размер образа: 200MB (содержимое: 53.8MB)

<img src="images/2.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 3: Подготовка кастомной страницы и Dockerfile
---
Создана директория custom-nginx, внутри:

Файл index.html с содержимым:
<html>
<head>
Hey, ZGU!
</head>
<body>
<p>I will be IT Engineer!</p>
</body>
</html>
Файл Dockerfile (предположительно с инструкциями для сборки образа)
<img src="images/3.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 4: Сборка пользовательского образа
---
Выполнена команда сборки:
docker build -t nimi2004/custom-nginx:1.0.0 .
Результат:

Образ успешно собран под тегом nimi2004/custom-nginx:1.0.0

Использован базовый образ nginx:1.21.1

Файл index.html скопирован в /usr/share/nginx/html/index.html

<img src="images/4.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 5: Запуск контейнера
---
Запущен контейнер на основе созданного образа:

docker run -d -p 8080:80 nimi2004/custom-nginx:1.0.0
ID контейнера: 24d6f22e2ed5...
Контейнер работает в фоновом режиме, порт 8080 хоста проброшен на порт 80 контейнера.
<img src="images/5.png" alt="Скриншот с заданными размерами" width="1000" height="auto">
Шаг 6: Проверка работоспособности
---
Выполнена проверка через curl:  
curl http://localhost:8080
Результат:
Получена HTML-страница, созданная на шаге 3, что подтверждает корректную работу кастомного Nginx.
<img src="images/6.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 7: Авторизация в Docker Hub
Выполнена команда:

docker login

Авторизация прошла успешно с использованием веб-интерфейса.
Предупреждение: Учетные данные хранятся незашифрованными в /root/.docker/config.json.
Рекомендуется настроить credential helper для безопасного хранения.
<img src="images/7.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 8: Публикация образа в Docker Hub
---
Выполнена команда:
docker push nimi2004/custom-nginx:1.0.0
Результат:

Образ успешно опубликован в репозитории docker.io/nimi2004/custom-nginx

Использовано многоуровневое хранение (layers) – большинство слоев уже присутствовали в Docker Hub

Размер образа в репозитории: 856 байт (дескриптор)

Digest: sha256:338ebff185ab4cd0e647122194c7e6c3b82963778020afb9955df3f5d7672f93
<img src="images/8.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 9: Попытка запуска контейнера из чужого образа
---
Выполнена команда:
docker run -d --name "Nimi-Djabbarov-custom-nginx-t2" -p 127.0.0.1:8080:80 wartabas/custom-nginx:1.0.0
Результат:

Образ wartabas/custom-nginx:1.0.0 успешно загружен

Ошибка: порт 8080 уже занят другим контейнером

Контейнер не запущен из-за конфликта портов

<img src="images/9.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 10: Переименование контейнера
---
Выполнена команда:
docker rename "Nimi-Djabbarov-custom-nginx-t2" custom-nginx-t2

Цель: Изменить имя неработающего контейнера для последующего запуска

<img src="images/10.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 11: Попытка запуска контейнера с собственным образом
---
Выполнена команда:

docker run -d --name "Nimi-Djabbarov-custom-nginx-t2" -p 127.0.0.1:8080:80 nimi2004/custom-nginx:1.0.0

Результат:

Создан контейнер, но не запущен

Ошибка: порт 8080 все еще занят

Проверка docker ps -a показывает:

Созданный контейнер в статусе "Created"

Работающий контейнер focused_boyd занимает порт 8080
<img src="images/11.png" alt="Скриншот с заданными размерами" width="1000" height="auto">
Шаг 12: Корректный запуск контейнера
---
Выполнена команда:

docker run -d --name "DjabbarovNimi-custom-nginx-t2" -p 127.0.0.1:8080:80 nimi2004/custom-nginx:1.0.0

Результат:

Контейнер успешно создан и запущен с ID d86d05181567

Порт 8080 привязан только к localhost (127.0.0.1)

<img src="images/12.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 13: Финальное переименование и диагностика
---
Выполнены команды:

Переименование контейнера:

docker rename "DjabbarovNimi-custom-nginx-t2" custom-nginx-t2   

Комплексная проверка:

date +"%d-%m-%Y %T.%N %Z"
sleep 0.150
docker ps
ss -tlpn | grep 127.0.0.1:8080
docker logs custom-nginx-t2 -n1
docker exec -it custom-nginx-t2 base64 /usr/share/nginx/html/index.html
<img src="images/13.png" alt="Скриншот с заданными размерами" width="1000" height="auto">
Шаг 14: Полная диагностика рабочего контейнера
---
Результаты проверки:

Дата и время: 17-01-2026 12:45:35.694093390 +07

Статус контейнера:

ID: d86d05181567

Образ: nimi2004/custom-nginx:1.0.0

Статус: "Up About a minute"

Порт: 127.0.0.1:8080→80/tcp

Имя: custom-nginx-t2

Сетевой статус:

Порт 8080 прослушивается на localhost

Процесс: docker-proxy (PID: 12370)

Логи Nginx:

Worker-процесс успешно запущен

Проверка содержимого:

Файл index.html успешно закодирован в base64

Проверка через curl подтверждает корректную работу веб-сервера
Финальный curl-тест:

curl http://127.0.0.1:8080

Вывод: корректная HTML-страница с сообщением "Hey, ZGU! I will be IT Engineer!"
<img src="images/14.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 15: Остановка NGINX в Docker-контейнере
---
Контейнер получил сигнал SIGINT (сигнал 2) — это команда на завершение работы (штатное отключение).

Рабочие процессы NGINX (с PID 31, 32, 33, 34) начали завершаться, о чём свидетельствуют сообщения [notice] <PID>#<PID>: exiting и [notice] <PID>#<PID>: exit.

Основной процесс (PID 1) фиксировал завершение дочерних процессов, получая сигналы SIGCHLD (сигнал 17) с указанием PID завершившихся воркеров и выводом сообщений о том, что рабочие процессы завершились с кодом 0 (успешное завершение).

Также фиксировались сигналы SIGIO (сигнал 29) — они связаны с операциями ввода/вывода.

В финале основной процесс также завершился ([notice] 1#1: exit).
<img src="images/15.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 16: Запуск остановленного контейнера
---
Выполнена команда:

docker start custom-nginx-t2

Результат:

Контейнер custom-nginx-t2 успешно запущен

Статус: "Up 4 seconds"

Порт: 127.0.0.1:8080→80/tcp

ID контейнера: d86d05181567
<img src="images/16.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 17: Вход в контейнер для настройки
---

Выполнена команда:

docker exec -it custom-nginx-t2 bash

Результат:

Успешный вход в контейнер custom-nginx-t2

Получен доступ к интерактивной оболочке bash

Текущая директория: корневая (/)

<img src="images/17.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 18: Просмотр конфигурации Nginx
---
Просмотрен файл конфигурации Nginx (предположительно /etc/nginx/nginx.conf или /etc/nginx/conf.d/default.conf)

Ключевые настройки:

Сервер слушает на порту 81 (IPv4)

Сервер слушает на порту 80 (IPv6)

Server name: localhost

Корневая директория: /usr/share/nginx/html

Индексные файлы: index.html index.htm

Настроены страницы ошибок (404, 50x)

<img src="images/18.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 19: Изменение конфигурации Nginx и проверка
---
Выполнены команды внутри контейнера:

Перезагрузка Nginx:
nginx -s reload

Результат: Успешная перезагрузка, процесс запущен

Проверка доступности порта 80:
curl http://127.0.0.1:80

Результат: Connection refused – порт 80 не слушается

Проверка доступности порта 81:
curl http://127.0.0.1:81

Результат: Успешно – получена HTML-страница с сообщением "Hey, ZGU! I will be IT Engineer!"

Вывод: После изменения конфигурации Nginx слушает только порт 81, порт 80 отключен.

<img src="images/19.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 20: Создание контейнера с volume
---

Выполнены команды:

Создание контейнера с Debian 7:

docker run -d --name debian-vol -v $(pwd):/data debian:7 sleep infinity

Результат:

Образ Debian:7 успешно загружен

Контейнер создан с ID ebf9e1ad16e302

Volume смонтирован: текущая директория хоста → /data в контейнере

Попытка создания контейнера с Debian latest:

docker run -d --name debian-vol -v $(pwd):/data debian:latest sleep infinity

Результат: Ошибка – имя контейнера "debian-vol" уже используется
<img src="images/20.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 21: Проверка работы volume в контейнере
---

Выполнены команды внутри контейнера Debian:

Просмотр содержимого директории /data:

ls -l /data

Результат: показаны два файла:

from_centos.txt (42 байта, создан 17 Jan 06:19)

from_host.txt (23 байта, создан 17 Jan 06:20)

Чтение содержимого файлов:

cat /data/from_centos.txt

Содержимое: "Файл создан внутри CentOS"

cat /data/from_host.txt

Содержимое: "Файл с хоста"
<img src="images/21.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 22: Создание и запуск Docker Compose конфигурации
---
Выполнены действия:

Созданы два файла конфигурации:

compose.yaml

docker-compose.yaml

Запуск Docker Compose:

docker compose up -d

Результаты:

Предупреждение: Обнаружены два файла конфигурации. Используется compose.yaml

Предупреждение: Атрибут version устарел и проигнорирован

Успешно запущены контейнеры:

Образ portainer/portainer-ce:latest успешно загружен

Созданы 11-12 слоев при загрузке образа

Контейнер task-portainer-1 успешно создан

<img src="images/22.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 23: Проверка всех контейнеров
---

Выполнена команда:

docker ps -a

Текущие контейнеры:
<img src="images/23.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 24: Добавление registry контейнера
---
Изменения после запуска дополнительных сервисов:

Выполнена повторная проверка:

docker ps -a

Обновленный список контейнеров:

<img src="images/24.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Ключевое изменение:

Добавлен контейнер Registry на порту 5000

Доступен по адресу: 0.0.0.0:5000

Шаг 25: Инспекция контейнера Nginx (начало)
---
Получена информация о контейнере custom-nginx-t2:

Безопасность:

AppArmorProfile: docker-default

Конфигурация запуска:

Args: ["nginx", "-g", "daemon off;"]

Cmd: ["nginx", "-g", "daemon off;"]

Entrypoint: ["/docker-entrypoint.sh"]

Окружение:

PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin

NGINX_VERSION=1.21.1

NJS_VERSION=0.6.1

PKG_RELEASE=1~buster
<img src="images/25.png" alt="Скриншот с заданными размерами" width="1000" height="auto">

Шаг 26: Инспекция контейнера Nginx (продолжение)
---
Дополнительная информация:

Сетевые настройки:

ExposedPorts: 80/tcp – порт 80 экспонирован внутри контейнера

Идентификация:

Hostname: d86d05181567 (совпадает с ID контейнера)

Image: nimi2004/custom-nginx:1.0.0

Метки (Labels):

maintainer: "NGINX Docker Maintainers <docker-maint@nginx.com>"

Сигналы управления:

StopSignal: SIGQUIT

Режимы работы:

OpenStdin: false

StdinOnce: false

Tty: false

User: "" (используется пользователь по умолчанию)

Volumes: null (не используются volumes)

WorkingDir: "" (рабочая директория по умолчанию)

Системная информация:

Created: 2026-01-17T05:43:44.554091141Z

Driver: overlayfs (используется файловая система OverlayFS)
<img src="images/26.png" alt="Скриншот с заданными размерами" width="1000" height="auto">