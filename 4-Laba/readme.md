# Лабораторная работа №4
**Выполнил:** Гагарин А.А.  
**Группа:** ИЭ-25  

## Задача 1: Настройка файрвола (UFW)

Для защиты сервера от несанкционированного доступа был установлен и настроен межсетевой экран **UFW** (*Uncomplicated Firewall*), который является удобной надстройкой над системным фильтром пакетов ядра Linux (`netfilter` / `iptables`).

**Выполненные действия:**
1. Установлен пакет `ufw` (`apt install -y ufw`).
2. Заданы политики по умолчанию: блокировка всех входящих соединений (`ufw default deny incoming`) и разрешение всех исходящих (`ufw default allow outgoing`).
3. Открыты порты исключительно для необходимых служб: **SSH (22/tcp)**, **HTTP (80/tcp)** и **HTTPS (443/tcp)** (`ufw allow ssh`, `ufw allow http`, `ufw allow https`).
4. Файрвол активирован командой `ufw enable`.
5. Проверены действующие правила на уровне UFW (`ufw status verbose`) и сгенерированные цепочки правил на уровне ядра (`iptables -L -v -n`).

<img width="1416" height="965" alt="image" src="https://github.com/user-attachments/assets/b229855b-d05f-4ade-9098-199431c599cc" />
<img width="1416" height="965" alt="image" src="https://github.com/user-attachments/assets/843cec33-2896-4c6e-b514-92ae34aefa7e" />
<img width="1416" height="965" alt="image" src="https://github.com/user-attachments/assets/bec7b4cb-f31c-41d1-971e-6f9f8402adfd" />
<img width="1416" height="965" alt="image" src="https://github.com/user-attachments/assets/f8be7e21-eca9-4473-a824-20ada69d1418" />

---

## Задача 2: Обеспечение безопасности системы

### 1. Автоматические обновления безопасности (`unattended-upgrades`)
Для своевременного закрытия критических уязвимостей без ручного вмешательства был установлен и настроен штатный пакет `unattended-upgrades` (`dpkg-reconfigure -plow unattended-upgrades`). Проверена конфигурация в файле `/etc/apt/apt.conf.d/20auto-upgrades`, подтверждающая ежедневное обновление списков пакетов и фоновую установку патчей безопасности.
<img width="1416" height="965" alt="image" src="https://github.com/user-attachments/assets/7d3e7760-a33b-4957-812e-27fa928d9686" />

### 2. Защита от брутфорс-атак (`fail2ban`)
Для защиты SSH-сервера от автоматического перебора паролей (*brute-force*) был установлен инструмент `fail2ban` (вместе с модулем `python3-systemd`). Создан локальный конфигурационный файл `/etc/fail2ban/jail.local`, в котором активирована секция `[sshd]` (`enabled = true`) и настроено чтение логов напрямую из журнала `systemd` (`backend = systemd`). Работоспособность защиты проверена через `fail2ban-client status sshd`.
<img width="1416" height="965" alt="image" src="https://github.com/user-attachments/assets/6b988480-64e5-4007-b8ea-7943a9b30d68" />

## Задача 3: Управление файловыми системами

Для расширения дискового пространства к виртуальной машине в VirtualBox был подключен дополнительный виртуальный жесткий диск объемом 1 ГБ (`/dev/sdb`).

**Выполненные действия:**
1. С помощью утилиты `fdisk /dev/sdb` на новом диске создана таблица разделов и основной раздел `/dev/sdb1`.
2. Раздел отформатирован в журналируемую файловую систему **ext4** (`mkfs.ext4 /dev/sdb1`).
3. Создан каталог `/mnt/storage`, определено уникальное значение `UUID` раздела (`blkid /dev/sdb1`) и добавлена запись в `/etc/fstab` с привязкой по `UUID` для автоматического монтирования диска при запуске ОС.
4. Корректность записи проверена командой `mount -a` и отображением смонтированных разделов через `lsblk -f` и `df -h`.
<img width="1416" height="965" alt="image" src="https://github.com/user-attachments/assets/b0e1023b-d2de-4e04-b63f-24131eaf4945" />

---

## Задача 4: Мониторинг дискового пространства

### 1. Анализ дискового пространства
Были изучены и применены на практике основные системные утилиты для мониторинга дисков и каталогов:
* `df -h` — анализ свободного и занятого пространства по смонтированным разделам;
* `du -sh /var/log/*` — подсчет объема конкретных директорий и файлов;
* `lsblk` — отображение дерева блочных устройств и точек монтирования;
* `fdisk -l` — просмотр подробной информации о таблицах разделов.
<img width="1416" height="965" alt="image" src="https://github.com/user-attachments/assets/e370aed5-efc9-45ce-a201-a8b98a185ea6" />
<img width="1416" height="965" alt="image" src="https://github.com/user-attachments/assets/ecab3cdc-2992-4116-8157-885fc0ba90b4" />

### 2. Скрипт оповещения и автоматизация через `cron`
Разработан bash-скрипт `/usr/local/bin/disktrevoga.sh`, который проверяет процент заполнения корневого раздела `/` и дополнительного диска `/mnt/storage`. При достижении порога **80%** скрипт записывает предупреждение с датой и временем в файл `/var/log/disktrevoga.log` и дублирует его в системный журнал (`logger`).
<img width="1416" height="965" alt="image" src="https://github.com/user-attachments/assets/62c1f71f-b84b-4cfe-9071-b603f3065976" />
<img width="1416" height="965" alt="image" src="https://github.com/user-attachments/assets/a0d53982-4679-4463-9cd3-a85f90040774" />

### 3. Тестирование работы скрипта
Для проверки корректности срабатывания оповещений на диск `/mnt/storage` был временно записан тестовый файл размером 850 МБ (`fallocate -l 850M /mnt/storage/musor.bin`), что довело заполнение раздела до **93%**. При запуске скрипт зафиксировал превышение порога и добавил запись в `/var/log/disktrevoga.log`, после чего тестовый файл был удален, а скрипт добавлен в планировщик `cron` (`0 * * * *`) для ежечасной проверки
<img width="1416" height="965" alt="image" src="https://github.com/user-attachments/assets/a0e1aac6-52be-4d0c-bb1f-7153de9b5242" />


