---
## Front matter
title: "Лабораторная работа № 14"
subtitle: "Настройка файловых служб Samba"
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

Приобретение навыков настройки доступа групп пользователей к общим ресурсам по протоколу SMB.

# Задание

1. Установите и настройте сервер Samba (см. раздел 14.4.1).
2. Настройте на клиенте доступ к разделяемым ресурсам (см. раздел 14.4.2).
3. Напишите скрипты для Vagrant, фиксирующие действия по установке и настройке
сервера Samba для доступа к разделяемым ресурсам во внутреннем окружении
виртуальных машин server и client. Соответствующим образом необходимо внести
изменения в Vagrantfile (см. раздел 14.4.3).


# Выполнение лабораторной работы

На сервере установим необходимые пакеты, создадим группу sambagroup для пользователей, которые будут работать с Samba-сервером, и присвоим ей GID 1010. Добавим пользователя user к группе sambagroup (рис. [-@fig:001]).

![Выполнение](image/1.png){#fig:001 width=70%}

Создадим общий каталог в файловой системе Linux, в который предполагается монтировать разделяемые ресурсы. В файле конфигурации /etc/samba/smb.conf: изменим параметр рабочей группы и в конце файла добавим раздел с описанием общего доступа к разделяемому
Убедимся, что мы не сделали синтаксических ошибок в файле smb.conf (рис. [-@fig:002]).

![Запустим код](image/2.png){#fig:002 width=70%}

Запустим домен Samba и посмотрим его статус (рис. [-@fig:003]).

![активен](image/3.png){#fig:003 width=70%}

Для проверки наличия общего доступа попробуем подключиться к серверу с помощью smbclient (рис. [-@fig:004]).

![Подключаемся](image/4.png){#fig:004 width=70%}

Посмотрим файл конфигурации межсетевого экрана для Samba, настроим межсетевой экран и права доступа для каталога с разделяемым ресурсом (рис. [-@fig:005]).

![настройка](image/5.png){#fig:005 width=70%}

Посмотрим контекст безопасности SELinux, настроим контекст безопасности SELinux для каталога с разделяемым ресурсом и проверим, что контекст безопасности изменился (рис. [-@fig:006]).

![Успешно](image/6.png){#fig:006 width=70%}

Разрешим экспортировать разделяемые ресурсы для чтения и записи, посмотрим UID вашего пользователя и в какие группы он включён. Под пользователем user попробуйте создадим файл на разделяемом ресурсе и добавим пользователя user в базу пользователей Samba (рис. [-@fig:007]).

![Добавление](image/7.png){#fig:007 width=70%}

**Монтирование файловой системы Samba на клиенте**

На клиенте установим необходимые пакеты и посмотрим файл конфигурации межсетевого экрана для клиента. Настроим межсетевой экран.
На клиенте создадим группу sambagroup и добавим в неё пользователя user  (рис. [-@fig:008]).

![Выполнение](image/8.png){#fig:008 width=70%}

На клиенте в файле конфигурации /etc/samba/smb.conf изменим параметр рабочей группы (рис. [-@fig:009]).

![Изменения](image/9.png){#fig:009 width=70%}

На клиенте получим доступ к общему ресурсу с помощью mount (рис. [-@fig:010]).

![Доступ](image/10.png){#fig:010 width=70%}

Для настройки работы с Samba с помощью файла учётных данных на клиенте создадим файл smbusers в каталоге /etc/samba с содержанием следующего формата (рис. [-@fig:011]).

![Скрипт](image/11.png){#fig:011 width=70%}

На клиенте в файле /etc/fstab добавим следующую строку (рис. [-@fig:012]).

![Скрипт](image/12.png){#fig:012 width=70%}

**Внесение изменений в настройки внутреннего окружения виртуальных машин**

На виртуальной машине server перейдем в каталог для внесения изменений
в настройки внутреннего окружения /vagrant/provision/server/, создадим в нём
каталог smb, в который поместим в соответствующие подкаталоги конфигурационные файлы.
В каталоге /vagrant/provision/server создадим исполняемый файл smb.sh и открыв его на редактирование, пропишем в нём следующий скрипт  (рис. [-@fig:013]).

![Скрипт](image/13.png){#fig:013 width=70%}

Тоже самое проделаем на клиенте

Для отработки созданных скриптов во время загрузки виртуальных машин server
и client в конфигурационном файле Vagrantfile необходимо добавить в соответствующих разделах конфигураций для сервера и клиента (рис. [-@fig:014]).

![Vagrantfile](image/14.png){#fig:014 width=70%}


# Выводы

Мы приобрели навыки настройки доступа групп пользователей к общим ресурсам по протоколу SMB.



