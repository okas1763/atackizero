# Atackizero

Карманный компьютер на Linux в собственном корпусе.

![Atackizero](docs/banner.svg)

Atackizero — самодельный мини-ПК. Внутри Orange Pi Zero 3W, экран 3,2 дюйма, клавиатура CardKB2 и литий-ионный аккумулятор. Корпус смоделирован в Shapr3D и закрывается верхней крышкой на болтиках M2 и M2.5.

Питание автономное: аккумулятор заряжается и поднимается до 5 В модулем на IP5310. Наружу выведены два порта USB-A.

## Сборка

| Спереди слева | Спереди | Спереди справа |
| --- | --- | --- |
| ![Сборка, спереди слева](photos/assembled-01-front-left.png) | ![Сборка, спереди](photos/assembled-02-front.png) | ![Сборка, спереди справа](photos/assembled-03-front-right.png) |
| Сверху | Слева | Со стороны портов |
| ![Сборка, сверху](photos/assembled-04-top.png) | ![Сборка, слева](photos/assembled-05-left.png) | ![Сборка, сторона портов](photos/assembled-06-port-side.png) |

## В разборе

| Сверху | Спереди слева | Спереди справа |
| --- | --- | --- |
| ![Разбор, сверху](photos/exploded-01-top.png) | ![Разбор, спереди слева](photos/exploded-02-front-left.png) | ![Разбор, спереди справа](photos/exploded-03-front-right.png) |
| Сбоку | Разнесённый вид | Сзади |
| ![Разбор, сбоку](photos/exploded-04-side.png) | ![Разбор, разнесённый вид](photos/exploded-05-spread.png) | ![Разбор, сзади](photos/exploded-06-rear.png) |

## Состав

| Узел | Что это |
| --- | --- |
| Плата | [Orange Pi Zero 3W](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-Zero-3W.html), Allwinner A733, питание Type-C 5 В / 3 А |
| Экран | [Waveshare 3.2inch HDMI LCD (H)](https://www.waveshare.com/3.2inch-hdmi-lcd-h.htm), IPS, 480×800, без тача |
| Клавиатура | [M5Stack Unit CardKB2](https://docs.m5stack.com/en/unit/Unit_CardKB2), 42 клавиши, в этой сборке по I2C |
| Питание | Модуль зарядки Li-ion с повышением до 5 В, 3 А, Type-C (IP5310) |
| Аккумулятор | 3,7 В, 3000 мА·ч, PL103665, 36×68×10 мм |
| USB | Плата [USBHUB_1T4, 29,5×18,8 мм](https://www.3dcontentcentral.cn/Download-Model.aspx?catalogid=171&id=2502883), автор модели wowai cheng, 13 апреля 2024, и два разъёма USB-A |
| Видео | Шлейф и адаптер HDMI-HD → Mini-HD SPEEDIER на Mini HDMI платы |
| Корпус | Собственная модель, в Shapr3D тело называется «Корпус для ATACKIPI» |

Память и накопитель зависят от конкретной платы Orange Pi Zero 3W: у линейки LPDDR5 до 16 ГБ и необязательные eMMC или UFS. В этой карточке вариант не зафиксирован.

## Модели

Файлы экспортированы из Shapr3D 26.221 5 декабря 2026. Единицы — миллиметры.

| Файл | Что внутри |
| --- | --- |
| [`cad/atackizero-assembly.step`](cad/atackizero-assembly.step) | Устройство целиком, в собранном виде |
| [`cad/atackizero-exploded.step`](cad/atackizero-exploded.step) | То же устройство в разнесённом виде |
| [`cad/atackizero-enclosure.step`](cad/atackizero-enclosure.step) | Корпус |

STEP лежат в Git LFS: обычный `git clone` скачает только указатели, пока не установлен [Git LFS](https://git-lfs.com/).

```bash
git lfs install
git clone <адрес-репозитория>
```

Открываются в Shapr3D, FreeCAD и других программах с поддержкой AP242. Чужие модели модулей не перелицензируются: список в [THIRD-PARTY.md](THIRD-PARTY.md).

## Порядок сборки

Порядок, в котором собрано это устройство.

1. На дисплее отпаять два контакта и припаять провода питания, плюс и минус.
2. Припаять два разъёма USB-A к плате USBHUB_1T4.
3. От хаба припаять кабель Type-C и подключить его к Orange Pi Zero 3W.
4. Припаять аккумулятор и кабель Type-C к модулю IP5310. Модуль заряжает ячейку и выдаёт 5 В.
5. Выход модуля подключить к питанию Orange Pi Zero 3W.
6. К пинам I2C на разъёме Orange Pi Zero 3W припаять провода и подключить CardKB2.
7. Подключить дисплей: питание — проводами, изображение — шлейфом через адаптер HDMI-HD → Mini-HD SPEEDIER.
8. Уложить сборку в корпус, закрыть верхней крышкой и закрутить болтики M2 и M2.5.

Литий-ионный аккумулятор нельзя замыкать. Перед пайкой на модуль IP5310 нужно сверить полярность ячейки. Заряд и повышение напряжения идут через этот модуль, а не напрямую в плату.

Корпус собран на болтиках M2 и M2.5.

```mermaid
flowchart LR
  BAT["Аккумулятор 3,7 В"] --> IP["IP5310"]
  CHARGE["Type-C зарядка"] --> IP
  IP -->|"5 В"| OPI["Orange Pi Zero 3W"]
  IP -->|"питание экрана"| LCD["Дисплей 3,2″"]
  OPI -->|"Mini HDMI"| LCD
  OPI -->|"USB"| HUB["USBHUB 1→4"]
  HUB --> USBA["2× USB-A"]
  OPI -->|"I2C"| KB["CardKB2"]
```

## Клавиатура и система

На плату ставятся официальные образы Orange Pi: Debian, Ubuntu или Android. Для этого устройства нужен Linux-образ с рабочим HDMI и I2C.

CardKB2 с завода сидит на I2C, адрес `0x5F`, 100 кГц. Режим включается сочетанием Fn + Sym + 1 и запоминается. На разъёме Grove у клавиатуры порядок линий GND, 5V, SDA, SCL. Чтение одного байта: код нажатой клавиши или `0x00`, если ничего не нажато. Описание регистров — в [документации M5Stack](https://docs.m5stack.com/en/unit/Unit_CardKB2).

Экран портретный, 480×800, 60 Гц. Для Raspberry Pi Waveshare публикует тайминги в [вики](https://www.waveshare.com/wiki/3.2inch_HDMI_LCD_(H)); на Orange Pi режим задаётся уже в конфигурации этой платы. Яркость меняется кнопками на плате дисплея.

## Файлы

- [photos/](photos) — рендеры: `assembled-*` собранный корпус, `exploded-*` разбор
- [cad/README.md](cad/README.md) — какой STEP за что отвечает
- [THIRD-PARTY.md](THIRD-PARTY.md) — чужие модели и ссылки на источники
