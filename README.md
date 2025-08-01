Описание
Решение автоматически обнаруживает и мониторинг сетевые туннели/узлы, собирая метрики:

Доступность (status)

Потери пакетов (loss)

Задержки (avg, max)

Джиттер (jitter).

Данные отправляются в Zabbix через Discovery, элементы создаются автоматически.

Решение обеспечивает строгое соблюдение концепции "активного агента" - все вычисления происходят на стороне хоста мониторинга.

Установка
Установка скрипта

Создайте каталог: C:\Windows\zabbix-agent\zabbix_tunnels_monitor

Разместите в нём 2 файла: 

VPN.exe — скрипт мониторинга.




tunnels.json — конфигурация туннелей.

Заполните файл tunnels.json

Добавьте в zabbix_agentd.conf:

AllowKey=system.run["C:\Windows\zabbix-agent\zabbix_tunnels_monitor\VPN.exe --discovery"]

AllowKey=system.run["C:\Windows\zabbix-agent\zabbix_tunnels_monitor\VPN.exe"]

DenyKey=system.run[*]


Описание файла конфигурации:

ZabbixSenderPath - путь до zabbix_sender.exe

ZabbixConfig - путь до конфигурации zabbix агента

ZabbixHost - имя хоста для мониторинга

Tunnels - блоки с конфигурациями туннелей:

Name - имя туннеля 

Target - ip или dns узла для мониторинга

PingCount - количество пингов

Timeout - таймаут пинга
