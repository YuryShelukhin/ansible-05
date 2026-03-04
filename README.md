# Домашнее задание к занятию 5 «Тестирование roles». Шелухин Юрий.

## Подготовка к выполнению

1. Установите molecule и его драйвера: `pip3 install "molecule molecule_docker molecule_podman`.

# 
Установим пакет. 
```
pipx install molecule
pipx inject molecule molecule-docker
pipx inject molecule molecule-podman
```

2. Выполните `docker pull aragast/netology:latest` —  это образ с podman, tox и несколькими пайтонами (3.7 и 3.9) внутри.
   

## Основная часть

Ваша цель — настроить тестирование ваших ролей. 
Задача — сделать сценарии тестирования для vector. 
Ожидаемый результат — все сценарии успешно проходят тестирование ролей.

### Molecule

1. Запустите  `molecule test -s ubuntu_xenial` (или с любым другим сценарием, не имеет значения) внутри корневой директории clickhouse-role, посмотрите на вывод команды. Данная команда может отработать с ошибками или не отработать вовсе, это нормально. Наша цель - посмотреть как другие в реальном мире используют молекулу И из чего может состоять сценарий тестирования.

#
Создадим сценарий.
`molecule init scenario`
Протестируем
`molecule test -s ubuntu_bionic`

<img src = "img/2-1-1.png" width = 60%>


2. Перейдите в каталог с ролью vector-role и создайте сценарий тестирования по умолчанию при помощи `molecule init scenario --driver-name docker`.

#
Создадим сценарий.
`molecule init scenario docker`

<img src = "img/2-2-1.png" width = 60%>

Отредактируем файл `molecule.yml`.


3. Добавьте несколько разных дистрибутивов (oraclelinux:8, ubuntu:latest) для инстансов и протестируйте роль, исправьте найденные ошибки, если они есть.

#
Добавим обозначенные дистрибутивы, протестируем. Подобрать версию python для теста роли с oraclelinux-8 не cмог.
Корректно удалось протестировать работу molecule с ubuntu-latest.
`molecule test`

<img src = "img/2-3-1.png" width = 60%>


4. Добавьте несколько assert в verify.yml-файл для  проверки работоспособности vector-role (проверка, что конфиг валидный, проверка успешности запуска и др.). 

#
В файле verify.yml использованы три модуля assert:
Assert Vector config exists – проверяет наличие файла /etc/vector/vector.yml.
Assert Vector configuration is valid – проверяет успешность валидации конфигурации (код возврата vector validate равен 0).
Assert Vector is running – проверяет, что процесс Vector запущен (код возврата pgrep -x vector равен 0).

<img src = "img/2-4-1.png" width = 60%>
<img src = "img/2-4-2.png" width = 60%>

5. Запустите тестирование роли повторно и проверьте, что оно прошло успешно.

#

<img src = "img/2-5-1.png" width = 60%>

6. Добавьте новый тег на коммит с рабочим сценарием в соответствии с семантическим версионированием.

[tag](https://github.com/YuryShelukhin/ansible-05/releases/tag/v1.1)

### Tox

1. Добавьте в директорию с vector-role файлы из [директории](./example).
2. Запустите `docker run --privileged=True -v <path_to_repo>:/opt/vector-role -w /opt/vector-role -it aragast/netology:latest /bin/bash`, где path_to_repo — путь до корня репозитория с vector-role на вашей файловой системе.

#
<img src = "img/3-2-1.png" width = 60%>

3. Внутри контейнера выполните команду `tox`, посмотрите на вывод.

#
<img src = "img/3-3-1.png" width = 60%>

Из вывода tox видно, что он последовательно создаёт виртуальные окружения с разными версиями Python и Ansible, и в каждом выполняет команду:

`molecule test -s compatibility --destroy always`  cd /opt/vector-role
.tox/py39-ansible219/bin/pip install --upgrade 'community.docker>=3.0.0'
tox

На команду выводится ошибка:
`CRITICAL 'molecule/compatibility/molecule.yml' glob failed`

что означает, что в моей роли отсутствует сценарий Molecule с именем compatibility.

Это происходит потому, в файле tox.ini (который находится в корне роли vector-role) определены несколько тестовых окружений (например, py37-ansible210, py39-ansible30 и т.д.), и для каждого из них задана команда запуска Molecule с параметром -s compatibility. 
Tox ожидает, что в директории molecule/ существует поддиректория compatibility/ с файлом molecule.yml, однако такого сценария нет.


5. Создайте облегчённый сценарий для molecule с драйвером molecule_podman. Проверьте его на исполнимость.

#

<img src = "img/3-5-1.png" width = 60%>

6. Пропишите правильную команду в `tox.ini`, чтобы запускался облегчённый сценарий.
8. Запустите команду `tox`. Убедитесь, что всё отработало успешно.

#
<img src = "img/3-6-1.png" width = 60%>

Проблема в том, что внутри контейнера aragast/netology:latest команда docker подменена на podman (эмуляция Docker CLI). При этом: molecule создаёт контейнеры через настоящий Docker Engine (сокет проброшен с хоста), но при попытке выполнить docker exec (через модули raw или command в prepare.yml) используется podman, который не видит контейнеры, созданные Docker’ом, и выдаёт ошибку no container with name "ubuntulatest" found. В результате этап prepare не может выполниться, а затем и converge падает с той же ошибкой. Tox не проходит ни в одном окружении. Кроме того, aragast не позволяет корректно отработать взаимодействие с необходимыми версиями Python и Ansible, поэтому выполнение некоторых этапов завершается ошибкой. 

В качестве решения необходимо установить настоящий Docker CLI внутри контейнера, удалив подмену podman, либо готовить новый контейнер взамен предложенногого в задании Aragast.

9. Добавьте новый тег на коммит с рабочим сценарием в соответствии с семантическим версионированием.


После выполнения у вас должно получится два сценария molecule и один tox.ini файл в репозитории. Не забудьте указать в ответе теги решений Tox и Molecule заданий. В качестве решения пришлите ссылку на  ваш репозиторий и скриншоты этапов выполнения задания. 

[tag](https://github.com/YuryShelukhin/ansible-05/releases/tag/v2.0)