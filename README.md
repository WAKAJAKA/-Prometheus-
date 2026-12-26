Домашнее задание к занятию «Система мониторинга Prometheus» (Lesson 9.4)
Выполнил: Когут И.В.
---
Задание 1. Установка Prometheus
Создан системный пользователь `prometheus` без возможности интерактивного входа в систему:
```bash
   getent passwd prometheus
   prometheus:x:1001:1001::/home/prometheus:/usr/sbin/nologin
   ```
Скачан дистрибутив Prometheus, бинарные файлы (`prometheus`, `promtool`) скопированы в `/usr/local/bin/`, конфигурационные файлы и консоли размещены в `/etc/prometheus/`, директория данных — `/var/lib/prometheus/`. Настроены права доступа для пользователя `prometheus`:
```bash
   ls -la /usr/local/bin/prometheus
   -rwxr-xr-x. 1 prometheus prometheus 137248903 дек 25 12:06 /usr/local/bin/prometheus
   ```
Создан и активирован systemd-юнит `/etc/systemd/system/prometheus.service`.
Результат проверки (`systemctl status prometheus`):
<img width="783" height="194" alt="Статус сервиса Prometheus" src="https://github.com/user-attachments/assets/b32351c3-671d-4a1a-909b-2e18c0adb7a5" />
---
Задание 2. Установка Node Exporter
Скачан дистрибутив `node_exporter`, бинарный файл размещён в `/usr/local/bin/`, назначены права пользователю `prometheus`:
```bash
   ls -la /usr/local/bin/node_exporter
   -rwxr-xr-x. 1 prometheus prometheus 25529539 дек 25 11:36 /usr/local/bin/node_exporter
   ```
Создан пользователь `node_exporter` без возможности интерактивного входа в систему (shell `/bin/false`).
Создан и активирован systemd-юнит `/etc/systemd/system/node-exporter.service`:
```ini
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
   ```
Результат проверки (`systemctl status node-exporter`):
<img width="838" height="211" alt="Статус сервиса Node Exporter" src="https://github.com/user-attachments/assets/cce83243-6d88-4b82-b579-c29f884552c4" />
---
Задание 3. Подключение Node Exporter к серверу Prometheus
В конфигурационный файл `/etc/prometheus/prometheus.yml` добавлена новая задача сбора метрик (`job_name: 'node_exporter'`) с указанием эндпоинта `localhost:9100`.
Конфигурация проверена утилитой `promtool`, сервис `prometheus` перезапущен.
Скриншот вкладки `Status -> Configuration`:
<img width="789" height="768" alt="Конфигурация Prometheus" src="https://github.com/user-attachments/assets/cef044e4-f746-4747-b852-188494f1005b" />
Скриншот вкладки `Status -> Targets`:
<img width="1200" height="352" alt="Таргеты Prometheus" src="https://github.com/user-attachments/assets/9d2f44dd-36a3-4854-9c0a-0fc2aecf4d3e" />
---
Задание 4*. Установка Grafana
Установлен и запущен сервис `grafana-server`.
В настройках профиля указаны ФИО пользователя.
Добавлен дашборд Node Exporter.
Скриншот интерфейса Grafana (профиль пользователя и дашборд):
<img width="800" height="404" alt="Интерфейс Grafana" src="https://github.com/user-attachments/assets/4f531bce-4789-4109-b0fe-0e5ea22226ac" />
Для RHEL-подобных ОС включён firewall и настроен проброс портов:
```bash
firewall-cmd --zone=public --add-port=3000/tcp --permanent
firewall-cmd --reload
```
