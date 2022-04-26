## Описание установки

Перед началом использования NanoPi NEO необходимо подготовить:
- NanoPi NEO;
- Карта памяти microSD / TFCard: класс 10 или выше, минимум 8 ГБ SDHC;
- Кабель питания microUSB. **Важно** обеспечить питание 5В / 2А;
- Хост-компьютер под управлением 64-разрядной системы Ubuntu.

***

## Получение образа операционной системы

Для начала необходимо [загрузить](https://download.friendlyelec.com/nanopineo) оригинальный образ системы.
Содержание архива приведено в таблице 1.

| Файлы изображений   |     Описание      |
|:----------:|:-------------:|
| nanopi-neo_sd_friendlycore-xenial_3.4_armhf_YYYYMMDD.img.zip |  Основано на UbuntuCore; ядро: Linux-3.4 |
| nanopi-neo_sd_friendlycore-xenial_4.14_armhf_YYYYMMDD.img.zip  |    Основано на UbuntuCore; ядро: Linux-4.14   |
| nanopi-neo_sd_friendlywrt_4.14_armhf_YYYYMMDD.img.zip | Основано на OpenWrt; ядро: Linux-4.14 |

Нами был выбран образ UbuntuCore с ядром Linux-4.14.

***

## Запись образа ОС на microSD
После загрузки архива необходимо распаковать выбранный образ. Это можно сделать с помощью терминальной команды:

```$ unzip nanopi-neo_sd_friendlycore-xenial_4.14_armhf_20191219.img.zip```

Следующим шагом является подключение microSD к хост-компьютеру и поиск раздела диска, относящегося к карте памяти. Это можно сделать с помощью команды:

```$ lsblk```

После выполнения данной команды будет показана информация об имеющихся устройствах:

| NAME | MAJ:MIN | RM | SIZE | RO | TYPE | MOUNTPOINT |
|------|:-------:|:--:|:----:|:--:|:----:|------------|
|  sda |   8:0   |  0 |465.8G| 0  | disk |            |
|├─sda1|   8:1   |  0 | 512M | 0  | part |  /boot/efi |
|├─sda2|   8:2   |  0 |461.8G| 0  | part |  /         |
|└─sda3|   8:3   |  0 |  3.5G| 0  | part |   [SWAP]   |
| sdb  |   8:16  |  1 |  7.4G| 0  | disk |            |
|└─sdb1|   8:17  |  1 | 7.4G | 0  | part |/media/flash|
|  sr0 |   11:0  |  1 | 1024M| 0  | rom  |            |

Далее можно произвести запись образа на sd-карту с помощью следующих команд:

```
$ sudo apt install pv
$ sudo umount /dev/sdb1
$ sudo dd if=nanopi-neo-core-qte-sd4g-20160704.img | pv | sudo dd of=/dev/sdX bs=16M
$ sync
```

После выполнения процедуры записи образа на sd-карту можно установить накопитель в плату NanoPi NEO и подключить кабели Ethernet и питания. Через некоторое время (5-10 секунд) в списке подключенных устройств роутера отобразится IP-адрес платы. Получив его, можно подключиться к плате по SSH. Данные для входа по умолчанию:

+ Non-root user.
```
     User Name: pi
     Password: pi
```

+ Root user.
```
     User Name: root
     Password: fa
```

Пример вывода консоли после подключения к плате по SSH:

```
$ ssh root@192.168.0.109
$ root@192.168.0.109's password: 
$ Welcome to Ubuntu 15.10 (GNU/Linux 3.4.39-h3 armv7l)
 
$ * Documentation:  https://help.ubuntu.com/
$ Last login: Wed Jul 20 09:41:53 2016
$ root@FriendlyARM:~#
```

Более подробную информацию можно получить на [FriendlyArm-Wiki | Раздел 6.2](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_NEO#System_Login)
