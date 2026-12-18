# Лабораторная работа №5: Сетевое взаимодействие, файловые серверы и мониторинг нагрузки

**Выполнил:** Гагарин А.А.  
**Группа:** ИЭ-25  

---

## Задание 1: Настройка сети для двух виртуальных машин, SSH и файрвол

### 1. Подготовка второй ВМ и настройка сети
Вместо того чтобы ставить новую ВМ с нуля, я просто клонировал текущую в VirtualBox (связанное клонирование) и сгенерировал ей новые MAC-адреса в режиме **Bridged Network**. На новой машине поправил имя хоста на `debian-client` в `/etc/hosts` и прописал статический айпишник `192.168.1.151` в `/etc/network/interfaces`.

<img width="1416" height="965" alt="Клонирование ВМ в VirtualBox" src="https://github.com/user-attachments/assets/ff23ebae-7fbf-4b8a-8cb5-ef370ed4a184" />

<img width="1416" height="965" alt="Настройка hostname в /etc/hosts" src="https://github.com/user-attachments/assets/ad9ccc35-b124-4044-83b2-a07ba109b61f" />

<img width="1416" height="965" alt="Настройка статического IP в /etc/network/interfaces" src="https://github.com/user-attachments/assets/626d7228-3007-400c-bb2d-5b043665ed53" />

<img width="1416" height="965" alt="Проверка сетевого интерфейса клиента" src="https://github.com/user-attachments/assets/99d04b44-e55c-4db8-abc8-390f7914c1f8" />

### 2. Проверка доступности, SSH-доступ между ВМ и UFW
Пропинговал машины друг с друга - всё отлично видится. Дальше сгенерил на клиенте новый SSH-ключик (`ed25519`), закинул его на сервер через `ssh-copy-id` и зашел по нему с клиента на сервер (даже проверил через `who`, что сессия идет именно с клиента). Плюс глянул статус файрвола `ufw status verbose` - там SSH и пинги разрешены.

<img width="1870" height="994" alt="Проверка ping между виртуальными машинами" src="https://github.com/user-attachments/assets/e3995d58-cd1f-4894-b562-3ca9bcd919fd" />

<img width="1840" height="972" alt="Генерация и копирование SSH-ключа с клиента на сервер" src="https://github.com/user-attachments/assets/d76d2f0e-629e-4ba3-8c0f-c2e66f1debd9" />

<img width="1840" height="972" alt="Успешный вход по SSH с клиента на сервер" src="https://github.com/user-attachments/assets/80f2c407-f7eb-4e1f-91bd-56cf97595657" />

<img width="1840" height="972" alt="Проверка статуса файрвола UFW" src="https://github.com/user-attachments/assets/8bfd8bbc-b45c-42b2-9c37-420692e3786e" />

---

## Задание 2: Настройка веб-сервера Nginx и клиента

На сервере вырубил Apache, чтобы он не занимал 80-й порт, скачал и поднял **Nginx**. Почистил стандартный `/var/www/html/index.html`, закинул туда свой простой HTML-код и открыл 80-й порт в UFW. На клиенте прописал в `/etc/hosts` локальный домен `debian-web.test` (так как `.local` конфликтовало с mDNS) и ткнулся в сервер через `curl` - страница успешно отдалась и по IP, и по домену.

<img width="1840" height="972" alt="Остановка Apache и установка Nginx" src="https://github.com/user-attachments/assets/616e0ced-a804-4250-9155-c28d826b50df" />

<img width="1840" height="972" alt="Подготовка index.html" src="https://github.com/user-attachments/assets/2ac8c37b-fb69-4504-969e-37b61b69a186" />

<img width="1840" height="972" alt="Содержимое тестовой HTML-страницы" src="https://github.com/user-attachments/assets/138e4105-fb0a-4327-a8ce-9bbba09fca47" />

<img width="1840" height="972" alt="Запуск Nginx и настройка UFW для 80 порта" src="https://github.com/user-attachments/assets/9ed3492d-e28e-4e73-8d39-87a6a7218c5e" />

<img width="1840" height="972" alt="Проверка веб-сервера с клиента через curl" src="https://github.com/user-attachments/assets/7acefd88-9952-4726-8e9c-4bf643231934" />

---

## Задание 3: Настройка NFS-сервера и клиента

Скачал на сервере `nfs-kernel-server`, создал общую папку `/srv/nfs/share` и разрешил клиенту (`192.168.1.151`) доступ к ней в `/etc/exports`. На клиенте поставил `nfs-common`, примонтировал шару в `/mnt/nfs/share`, создал там тестовый файлик и убедился, что он появился на сервере. Чтобы при перезагрузке всё не слетало, прописал постоянное монтирование в `/etc/fstab` с опцией `_netdev`. Дополнительно настроил маппинг прав через UID/GID (`all_squash,anonuid=1000,anongid=1000`), чтобы создаваемые файлы сразу принадлежали моему пользователю `andrew`.

<img width="1840" height="972" alt="Установка nfs-kernel-server на сервере" src="https://github.com/user-attachments/assets/b52fd3df-993c-4c20-a820-1ce359b6c152" />

<img width="1840" height="972" alt="Настройка экспорта каталога в /etc/exports" src="https://github.com/user-attachments/assets/3f6eea7a-b2f8-4a19-bacc-d465117a3ed0" />

<img width="1840" height="972" alt="Установка nfs-common на клиенте" src="https://github.com/user-attachments/assets/cf115ed1-a8c7-4be9-afac-5477c2dafd8f" />

<img width="1840" height="972" alt="Монтирование NFS, проверка файла и настройка /etc/fstab" src="https://github.com/user-attachments/assets/3481df9e-9900-49eb-b800-9b90555e6ed8" />

<img width="1840" height="972" alt="Настройка маппинга UID/GID на сервере" src="https://github.com/user-attachments/assets/773d3950-1809-48ae-a042-1212f5db9e1e" />

<img width="1840" height="972" alt="Проверка владельца файлов по UID/GID на клиенте" src="https://github.com/user-attachments/assets/0f85ecce-a615-4f9a-9902-697bee6f2e09" />

---

## Задание 4: Настройка Samba-сервера для совместного доступа к файлам

Поставил на сервере `samba`, подготовил общую папку `/home/admin/shared`, завел пользователей `admin` и `user1` и задал им отдельные пароли для Samba через `smbpasswd -a`. В `/etc/samba/smb.conf` дописал секцию `[shared]` с ограничением доступа по IP (`hosts allow`), проверил конфиг утилитой `testparm -s`, перезапустил `smbd` и открыл порты в UFW. На клиенте поставил `smbclient` и спокойно подключился к папке под `admin`. Для полной наглядности также зашел в эту общую папку через графический файловый менеджер со своего основного ПК.

<img width="1840" height="972" alt="Установка Samba на сервере" src="https://github.com/user-attachments/assets/13d8a7f2-c721-408a-861c-e82303ab3c13" />

<img width="1840" height="972" alt="Подготовка каталога и пользователей Samba" src="https://github.com/user-attachments/assets/c4ad27aa-1a5a-4d69-9eae-31ab3005c490" />

<img width="1840" height="972" alt="Добавление секции shared в smb.conf" src="https://github.com/user-attachments/assets/523088ba-359e-41a2-8886-0879877e5199" />

<img width="1840" height="972" alt="Проверка конфигурации Samba через testparm" src="https://github.com/user-attachments/assets/ca37815b-cbe7-407c-afed-61655db05962" />

<img width="1840" height="972" alt="Перезапуск smbd и настройка правил UFW" src="https://github.com/user-attachments/assets/29591419-930c-4d07-b60b-b4998ed007b2" />

<img width="1840" height="972" alt="Установка smbclient на клиенте" src="https://github.com/user-attachments/assets/02d9e99f-0e5b-45f9-aec5-b15ba7be4064" />

<img width="1840" height="972" alt="Подключение к общему ресурсу через smbclient" src="https://github.com/user-attachments/assets/0e37f44a-0377-4edd-bce7-a162586b1121" />

<img width="1840" height="972" alt="Подключение к Samba-ресурсу через графический файловый менеджер" src="https://github.com/user-attachments/assets/e0720cc5-bd14-4198-8c7b-bf6c02762148" />

---

## Задание 5: Мониторинг сетевой активности (`tcpdump`)

Установил на сервере сниффер `tcpdump` и запустил перехват HTTP-трафика (80-й порт) на интерфейсе `enp0s3` с записью дампа в файл `traffic.pcap`. Пока шел захват, накидал с клиента пару запросов через `curl`, остановил перехват и прочитал сохраненный файл `traffic.pcap` через флаг `-r` - все пакеты между клиентом и сервером четко зафиксировались.

<img width="1840" height="972" alt="Установка tcpdump и захват сетевого трафика" src="https://github.com/user-attachments/assets/ac7c647a-c4e0-4508-81ff-6036a03de043" />

<img width="1840" height="972" alt="Чтение сохраненного дампа traffic.pcap" src="https://github.com/user-attachments/assets/ba5147c5-3a39-4788-b653-ce0357e17d68" />

---

## Задание 6: Мониторинг ресурсов и нагрузочное тестирование (`top` и `ab`)

Поставил на сервере пакет apache2-utils (ради утилиты ab - Apache Benchmark) и запустил top. В режиме покоя проц отдыхал на 99.7%, оперативки было занято всего 351.7 МБ из 1973.9 МБ, load average держался на уровне 0.06, зомби-процессов - 0, а сам nginx вообще висел в фоне с нулевой нагрузкой на ЦП. После этого устроил серверу стресс-тест с клиента на 50к запросов и в реальном времени поймал в top, как рабочий процесс nginx (PID 1260) вылетел в самый топ с загрузкой 96.3% CPU и 0.3% MEM (около 5.4 МБ), при этом простой процессора упал до нуля.
<img width="1840" height="972" alt="Установка apache2-utils и мониторинг top в режиме покоя" src="https://github.com/user-attachments/assets/ba35863b-7f5b-43d7-87ad-6b5618a9e266" />

<img width="1840" height="972" alt="Мониторинг нагрузки на Nginx в top во время стресс-теста ab" src="https://github.com/user-attachments/assets/1ffdbf4f-81dc-4ba0-8ecd-0675d4a5dcc9" />
