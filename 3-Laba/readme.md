# Лабораторная работа №2
**Выполнил:** Гагарин А.А.  
**Группа:** ИЭ-25  

---

## Задача 1

Глянул лист репозиториев.
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/9d9d0dd6-a078-4054-95db-4ee0ddc7b39b" />

Предварительно глянул можно ли, что обновить и обновился
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/72e043c3-7447-47d9-86a6-04d1693cf087" />

Написал Bash-скрипт
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/2c7d4b09-1816-44ee-a7e8-6bb61542c88b" />

Дал ему права на исполнение и запустил
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/8da6d1f6-5b61-4bbd-aa08-3d6765bdb435" />

Вот он сработал без проблем
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/70857dde-fecd-42ac-9d87-0217f04a7b93" />

## Задача 2

Запустил apache2, кинул в автозагрузки. Посидел поигрался-поглядел команды systemctl
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/59a644dd-252b-4e2f-b00b-e6a5aba9423c" />

С SSH решил не морочиться и не играться, так как уже понятно, что она в автозапуске и работает, ибо я подключаюсь к ВМ через консоль своей системы. А команды systemctl я поглядел и на apache2
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/59087871-4cfb-4076-b1d4-a8115b456d8d" />

Настроил ежедневный перезапуск в 13:00 для apache2
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/b5dec144-be2b-4ed6-a902-10d59103bcea" />

Ну тут я просто переглядел, что всё записано как надо, не хотел открывать вновь нано
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/f851b763-e591-4b3d-8c57-f4db5d6815c6" />

## Задача 3

Прежде чем настраивать IP адрес для ВМ, пошёл поглядел вообще чё у меня там по ip ещё раз. Также пинганул адрес на который буду использовать (банальная проверка на автомате, мало ли)
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/14fe930c-63f5-4f4b-9c58-53eee966e79a" />

Зашёл и прописал статику в интерфейс
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/d7a15540-7d33-425a-ba70-2c6120ba1fea" />

Зашёл и дописал DNS в дополнение к адресу роутера
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/8c8a1d5e-761e-4ca1-ba53-f7aed3209d8d" />

Переключил сетевую службу на статику
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/d6e7ee4a-4f38-4446-9eae-0914709b9364" />

После переключения - чёт не выкинуло и начал разбираться в чём дело. Увидел, что динамика все ещё висит. Переключился через статический IP и насильно убил динамику. Сверху сделал ребут ВМки.
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/ad7170ee-7c92-4989-b9e9-f971f658d867" />

Вот теперь переключилось
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/27001894-4236-4693-b915-9c464a17ba9f" />

После перезапуска слетел DNS, пошёл возращать обратно. Кажись при отключении dhcpcd он очистил за собой resolv.conf
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/d0304e5f-2195-4ca4-a0ae-53a533685e78" />

Пропинговался для проверки, что выход есть.
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/c49eb0d0-a28a-41e8-acbb-bced54025f53" />

## Задача 4

Сделал всю диагностику
<img width="1380" height="898" alt="image" src="https://github.com/user-attachments/assets/ecf7b1c8-7cd7-45f8-9ecd-41f3c55201d7" />
