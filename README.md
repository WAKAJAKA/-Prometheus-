
# Домашнее задание к занятию "`Название занятия`" - `Фамилия и имя студента`


### Инструкция по выполнению домашнего задания

   1. Сделайте `fork` данного репозитория к себе в Github и переименуйте его по названию или номеру занятия, например, https://github.com/имя-вашего-репозитория/git-hw или  https://github.com/имя-вашего-репозитория/7-1-ansible-hw).
   2. Выполните клонирование данного репозитория к себе на ПК с помощью команды `git clone`.
   3. Выполните домашнее задание и заполните у себя локально этот файл README.md:
      - впишите вверху название занятия и вашу фамилию и имя
      - в каждом задании добавьте решение в требуемом виде (текст/код/скриншоты/ссылка)
      - для корректного добавления скриншотов воспользуйтесь [инструкцией "Как вставить скриншот в шаблон с решением](https://github.com/netology-code/sys-pattern-homework/blob/main/screen-instruction.md)
      - при оформлении используйте возможности языка разметки md (коротко об этом можно посмотреть в [инструкции  по MarkDown](https://github.com/netology-code/sys-pattern-homework/blob/main/md-instruction.md))
   4. После завершения работы над домашним заданием сделайте коммит (`git commit -m "comment"`) и отправьте его на Github (`git push origin`);
   5. В личном кабинете прикрепите и отправьте ссылку на решение в виде md-файла в вашем Github.
   6. Любые вопросы по выполнению заданий спрашивайте в разделе “Вопросы по заданию” в личном кабинете.
   
Желаем успехов в выполнении домашнего задания!
   
### Дополнительные материалы, которые могут быть полезны для выполнения задания

1. [Руководство по оформлению Markdown файлов](https://gist.github.com/Jekins/2bf2d0638163f1294637#Code)

# Домашнее задание к занятию «Система мониторинга Prometheus» (Lesson 9.4)

**Выполнил:** Когут И.В

---

## Задание 1. Установка Prometheus

1. Создан системный пользователь `prometheus` без возможности интерактивного входа в систему.  
getent passwd prometheus
prometheus:x:1001:1001::/home/prometheus:/usr/sbin/nologin
2. Скачан дистрибутив Prometheus, бинарные файлы (`prometheus`, `promtool`) скопированы в `/usr/local/bin/`, конфигурационные файлы и консоли размещены в `/etc/prometheus/`, директория данных — `/var/lib/prometheus/`. Настроены права доступа для пользователя `prometheus`.
 ls -la /usr/local/bin/prometheus
-rwxr-xr-x. 1 prometheus prometheus 137248903 дек 25 12:06 /usr/local/bin/prometheus

3. Создан и активирован systemd-юнит `/etc/systemd/system/prometheus.service`.

 ls -la /etc/systemd/system/prometheus.service
/etc/systemd/system/prometheus.service

**Результат проверки (`systemctl status prometheus`):**
<img width="783" height="194" alt="image" src="https://github.com/user-attachments/assets/b32351c3-671d-4a1a-909b-2e18c0adb7a5" />

![Статус сервиса Prometheus](
)

---

## Задание 2. Установка Node Exporter

1. Скачан дистрибутив `node_exporter`, бинарный файл размещён в `/usr/local/bin/`, назначены права пользователю `prometheus`.
 prometheus prometheus 25529539 дек 25 11:36 /usr/local/bin/node_exporter
 Создан пользователь /home/node_exporter:/bin/false  без возможности интерактивного входа в систему.
2. Создан и активирован systemd-юнит `/etc/systemd/system/node-exporter.service`.
 [Unit]
Description=Node Exporter
After=network.target

[Service]
User=node_exporter
Group=node_exporter
Type=simple
ExecStart=/usr/local/bin/node_exporter

[Install]
WantedBy=multi-user.target

**Результат проверки (`systemctl status node-exporter`):**

![Статус сервиса Node Exporter](<img width="838" height="211" alt="image" src="https://github.com/user-attachments/assets/cce83243-6d88-4b82-b579-c29f884552c4" />

)

---

## Задание 3. Подключение Node Exporter к серверу Prometheus

1. В конфигурационный файл `/etc/prometheus/prometheus.yml` добавлена новая задача сбора метрик (`job_name: 'node_exporter'`) с указанием эндпоинта `localhost:9100`.
2. Конфигурация проверена утилитой `promtool`, сервис `prometheus` перезапущен.

**Скриншот вкладки `Status -> Configuration`:**

![Конфигурация Prometheus](<img width="789" height="768" alt="image" src="https://github.com/user-attachments/assets/c89bb052-ca06-40e3-83ca-04bb6d88e757" />
)

**Скриншот вкладки `Status -> Targets`:**

![Таргеты Prometheus](<img width="2551" height="471" alt="image" src="https://github.com/user-attachments/assets/d636e76a-238b-4934-ab17-540669c6d167" />)


---

## Задание 4*. Установка Grafana

1. Установлен и запущен сервис `grafana-server`.
2. В настройках профиля указаны ФИО пользователя.
3. Добавлен Дашборд Node_exporter
**Скриншот интерфейса Grafana (профиль пользователя):**


![Интерфейс Grafana](<img width="1969" height="994" alt="grafana_dashbord" src="https://github.com/user-attachments/assets/694538b2-779e-4c19-907c-b1f3ff41f5bf" />
)
<img width="1969" height="994" alt="grafana_dashbord" src="https://github.com/user-attachments/assets/4f531bce-4789-4109-b0fe-0e5ea22226ac" />


****Для R-Hell подобный ОС включен firewall и сделан проброс порторв
firewall-cmd --zone=public --add-port=3000/tcp и других сервисов

