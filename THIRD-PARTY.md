# Сторонние изделия и модели

Корпус и описание сборки — проект Atackizero. Готовые модули и импортированные 3D-модели принадлежат их авторам. Этот репозиторий их не перелицензирует: они лежат внутри экспорта Shapr3D, чтобы сборку можно было открыть целиком.

## То, из чего собрано устройство

| Изделие | Источник |
| --- | --- |
| Orange Pi Zero 3W | [orangepi.org](http://www.orangepi.org/html/hardWare/computerAndMicrocontrollers/details/Orange-Pi-Zero-3W.html) |
| Waveshare 3.2inch HDMI LCD (H) | [страница](https://www.waveshare.com/3.2inch-hdmi-lcd-h.htm), [вики](https://www.waveshare.com/wiki/3.2inch_HDMI_LCD_(H)), [3D-файл производителя](https://files.waveshare.com/upload/7/71/3.2inch_HDMI_LCD_%28H%29_3D_File.zip) |
| M5Stack Unit CardKB2 | [docs.m5stack.com](https://docs.m5stack.com/en/unit/Unit_CardKB2) |
| USBHUB_1T4, 29,5×18,8 мм | Модель wowai cheng, 13 апреля 2024, [3D ContentCentral](https://www.3dcontentcentral.cn/Download-Model.aspx?catalogid=171&id=2502883) |
| Модуль заряда и Step-Up 5 В, 3 А | Плата на контроллере IP5310 |
| Аккумулятор Heltec V4, 3,7 В, 3000 мА·ч, PL103665 | Ячейка в сборке |
| Адаптер HDMI-HD → Mini-HD SPEEDIER | Шлейф изображения на Mini HDMI платы |

В дереве STEP клавиатура встречается и как CardKB2 по описанию сборки, и как импортированные тела `cardkb.step`, `CardKB(No Groove Connector).stl`, `M5Stack CardKB ATMega8A`.

## Что ещё попало в экспорт Shapr3D

Shapr3D выгрузил в те же STEP библиотечные тела, которые были в документе. Среди имён есть:

- `RASPBERRY_PI_5.STEP` и детали платы Raspberry Pi 5
- `Geekworm X1001` / `Geekwork X1001 NVME Hat`
- `SparkFun_Blackberry_Trackballer_Breakout.stl`
- корпусный разъём M.2 и модель `sk hynix nvme`
- стандартный крепёж DIN

Собранный Atackizero, как он описан в README, на этих платах не основан: компьютер в корпусе — Orange Pi Zero 3W. Имена Raspberry Pi, Geekworm и остальных библиотечных тел оставлены как в файле, без смены геометрии.
