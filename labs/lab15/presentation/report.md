---
## Front matter
title: "Лабораторная работа № 15"
subtitle: "Настройка сетевого журналирования"
author: "Жукова София Викторовна"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography
bibliography: bib/cite.bib
csl: pandoc/csl/gost-r-7-0-5-2008-numeric.csl

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: true # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: IBM Plex Serif
romanfont: IBM Plex Serif
sansfont: IBM Plex Sans
monofont: IBM Plex Mono
mathfont: STIX Two Math
mainfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
romanfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
sansfontoptions: Ligatures=Common,Ligatures=TeX,Scale=MatchLowercase,Scale=0.94
monofontoptions: Scale=MatchLowercase,Scale=0.94,FakeStretch=0.9
mathfontoptions:
## Biblatex
biblatex: true
biblio-style: "gost-numeric"
biblatexoptions:
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---

# Цель работы

Получение навыков по работе с журналами системных событий.

# Задание

1. Настройте сервер сетевого журналирования событий (см. раздел 15.4.1).
2. Настройте клиент для передачи системных сообщений в сетевой журнал на сервере
(см. раздел 15.4.2).
3. Просмотрите журналы системных событий с помощью нескольких программ (см.
раздел 15.4.3). При наличии сообщений о некорректной работе сервисов исправьте
ошибки в настройках соответствующих служб.
4. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке
сетевого сервера журналирования (см. раздел 15.4.4).


# Выполнение лабораторной работы

**Настройка сервера сетевого журнала**

На сервере создадим файл конфигурации сетевого хранения журналов (рис. [-@fig:001]).

![Создаем](image/1.png){#fig:001 width=70%}

В файле конфигурации /etc/rsyslog.d/netlog-server.conf включии приём записей журнала по TCP-порту 514 (рис. [-@fig:002]).

![Включим](image/2.png){#fig:002 width=70%}

Перезапустим службу rsyslog и посмотрим, какие порты, связанные с rsyslog, прослушиваются (рис. [-@fig:003]).

![Порты](image/3.png){#fig:003 width=70%}

На сервере настроим межсетевой экран для приёма сообщений по TCP-порту 514 (рис. [-@fig:004]).

![Настройка](image/4.png){#fig:004 width=70%}

**Настройка клиента сетевого журнала**

На клиенте создадим файл конфигурации сетевого хранения журналов и включим перенаправление сообщений журнала на 514 TCP-порт сервера (рис. [-@fig:005]).

![Скрипт](image/5.png){#fig:005 width=70%}

**Просмотр журнала**

На сервере просмотрим один из файлов журнала (рис. [-@fig:006]).

![Файл](image/6.png){#fig:006 width=70%}

На сервере под пользователем user запустим графическую программу для просмотра журналов (рис. [-@fig:007]).

![Запустим](image/7.png){#fig:007 width=70%}

**Внесение изменений в настройки внутреннего окружения виртуальных машин**

На виртуальной машине server перейдем в каталог для внесения изменений в настройки внутреннего окружения /vagrant/provision/server/, создадим в нём каталог netlog, в который поместим в соответствующие подкаталоги конфигурационные файлы (рис. [-@fig:008]).

![Выполнение](image/8.png){#fig:008 width=70%}

В каталоге /vagrant/provision/server создадим исполняемый файл netlog.sh и открыв его на редактирование, пропишем в нём следующий скрипт:(рис. [-@fig:009]).

![Скрипт](image/9.png){#fig:009 width=70%}

На клиенте выполним тоже самое (рис. [-@fig:010]).

![Скрипт](image/10.png){#fig:010 width=70%}

Для отработки созданных скриптов во время загрузки виртуальных машин server и client в конфигурационном файле Vagrantfile необходимо добавить в соответствующих разделах конфигураций для сервера и клиента: (рис. [-@fig:011]).

![Vagrantfile](image/11.png){#fig:011 width=70%}

**Контрольные вопросы**

Ниже ответы на контрольные вопросы к лабораторной работе № 15 «Настройка сетевого журналирования». Формулировки сделаны в учебном стиле, чтобы их можно было использовать в отчёте.

## **Контрольные вопросы**

**1. Какой модуль rsyslog вы должны использовать для приёма сообщений от journald?**

`imjournal` - модуль rsyslog, предназначенный для получения сообщений из системного журнала systemd-journald.

**2. Как называется устаревший модуль, который можно использовать для включения приёма сообщений журнала в rsyslog?**

`imuxsock` - модуль для получения сообщений через Unix-сокет syslog.

**3. Чтобы убедиться, что устаревший метод приёма сообщений из journald в rsyslog не используется, какой дополнительный параметр следует использовать?**

Параметр `ForwardToSyslog=no` в конфигурации journald. Он отключает пересылку сообщений из journald в syslog через сокет.

**4. В каком конфигурационном файле содержатся настройки, которые позволяют вам настраивать работу журнала?**

`/etc/rsyslog.conf` - основной конфигурационный файл службы rsyslog. Дополнительные настройки могут находиться в каталоге `/etc/rsyslog.d/`.

**5. Каким параметром управляется пересылка сообщений из journald в rsyslog?**

`ForwardToSyslog` - параметр конфигурации journald, управляющий пересылкой сообщений в syslog.

**6. Какой модуль rsyslog вы можете использовать для включения сообщений из файла журнала, не созданного rsyslog?**

`imfile` - модуль, позволяющий читать сообщения непосредственно из файлов журналов и передавать их в rsyslog.

**7. Какой модуль rsyslog вам нужно использовать для пересылки сообщений в базу данных MariaDB?**

`ommysql` - модуль rsyslog для передачи сообщений в базу данных MySQL и совместимые с ним системы, включая MariaDB.

**8. Какие две строки вам нужно включить в rsyslog.conf, чтобы позволить текущему журнальному серверу получать сообщения через TCP?**

```
$ModLoad imtcp
$InputTCPServerRun 514
```

Первая строка загружает модуль `imtcp`, вторая включает приём сообщений через TCP-порт 514.&#x20;

015-netlog.pdf



**9. Как настроить локальный брандмауэр, чтобы разрешить приём сообщений журнала через порт TCP 514?**

Выполнить команды:

```
firewall-cmd --add-port=514/tcp
firewall-cmd --add-port=514/tcp --permanent
```

Первая команда открывает порт до перезагрузки, вторая сохраняет правило постоянно.



# Выводы

Мы приобрели навыки по работе с журналами системных событий.


