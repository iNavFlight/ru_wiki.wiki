# HOWTO настройка iNAV для самолета

## Содержание
1. Фичи :)

2. Что потребуется

3. Прошивка iNAV на CC3D.

4. Основные настройки

Ориентация полетного контроллера.

Настройки портов

Конфигурация

Failsafe

Настройка передатчика

Закладка Motors

Закладка Servo setup

Рекомендуемая разводка питания

Настройка и подключение OSD



## 1. Features
- Стабилизация полета (Angle, Horizon режимы)
- RTH (барометр и компас не нужны для самолета)
- Полет по точкам (с EZGUI android apk).
- Мониторинг тока и напряжения батареи
- Мониторинг RSSI
- Failsafe
- и т.д.

## 2. Что потребуется
- Полетный контроллер (один из списка поддерживаемых, это how-to показывает как настроить CC3D)
- OSD (minimOSD или любое другое, поддерживаемое iNAV или CF)
- GPS приемник (любой, поддерживающий 5Hz и более)
- FPV оборудование, самолет, радиоуправление

## 3. Прошивка iNAV в CC3D.
Сначала необходимо скачать скомпилированную прошивку под полетный контроллер. На момент правки этого HowTo самой свежей является INAV 1.6. Качаем ее [отсюда](https://github.com/iNavFlight/inav/releases). Для CC3D существует две версии - под PWM приемник и под PPM. Далее пользуясь многочисленными [видео инструкциями](https://www.youtube.com/watch?v=nb0ZSVMW4cQ) о том, как на CC3D прошить что-то другое кроме OpenPilot на этот контроллер. Конечно, не забываем на этапе выбора файла прошивки указать прошивку предварительно скачанную с github. Кроме этого, не забудьте отключить сервы от полетного контроллера, так как это может как помешать прошивке так и испортить сами серво, так как по-умолчанию на PWM выходах присутствует сигнал высокой частоты под коптерные ESC. Поэтому делам так: отключаем все от полетного контроллера, прошиваем, конфигурируем полетный контроллер под самолет и подключаем сервы.

## 4. Основные настройки

### Настройка портов
Настройка портов выполняется на закладке Ports ![Ports tab](http://s8.hostingkartinok.com/uploads/images/2017/02/631dc2afa3f22266a8308532735b836e.png).

* UART1 - Оставляем значение по умолчанию. Сюда подключаем или OSD для полетов или FTDI для настроек.
* UART3 - для GPS. Включите эту опцию и установите скорость. Кроме этого необходимо на закладке Configuration установить что будет использоваться GPS для навигации и выбрать UBX режим. Помните, что применяя ublox приемники серии 6-8 нет необходимости их подключения к компьютеру и конфигурирования при помои u-center. iNAV все сделает сам.

### Калибровка датчиков контроллера.
Используя инструкцию по шеститочечной [калибровке акселерометра](https://github.com/iNavFlight/ru_wiki/wiki/4.-%D0%9A%D0%B0%D0%BB%D0%B8%D0%B1%D1%80%D0%BE%D0%B2%D0%BA%D0%B0-%D1%81%D0%B5%D0%BD%D1%81%D0%BE%D1%80%D0%BE%D0%B2) выполните калибровку. Обратите внимание, что ориентация на изображениях инструкции - это ориентация полетного контроллера, а не летательного аппарата. После выполнения калибровки можно устанавливать полетный контроллер в самолет.

### Выбор микшера
После калибровки пришло время указать что же за летательный аппарат будет эксплуатироваться под управлением iNAV.

Для самолета есть три варианта: Airplane (Классика), Flying Wing (Летающее крыло) и Custom (Свой вариант). 
![Mixer Type](http://s8.hostingkartinok.com/uploads/images/2017/02/cbcafe5219dcc85798b0cf2e2a86fcde.png)

### Ориентация полетного контроллера.

Полетный контроллер можно устанавливать в самолет под любым удобным углом. Для этого переходим на закладку Configuration и в разделе Board and sensor Alignment устанавливаем то, как ориентирован полетный контроллер. Например, если у вас полетный контроллер установлен так, что USB разъем "смотрит" влево по направлению полета, то устанавливаем Yaw degrees = 90. Если USB разъем получился слева, то Yaw degrees = 270.

![Board Orientation](http://s8.hostingkartinok.com/uploads/images/2017/02/5fc75e098b96313009ac4a192954b714.png)

Теперь можно подключать оборудование в соответствии со схемами:

PWM приемник ([Кликаем сюда](http://s8.hostingkartinok.com/uploads/images/2016/02/a47fb019c7783371053239a3d23a8d46.jpg) чтоб посмотреть фотографию реального оборудования)
Для того, чтобы iNAV понимал PWM на входе, используется прошивка inav_1.6.0_CC3D.hex

<img src="http://s8.hostingkartinok.com/uploads/images/2016/02/4e641362191528c42758d626757b747a.png" width="400" height="300" />

PPM Приемник. Это рекомендуемая конфигурация. Для нее нужно использовать прошивку inav_1.6.0_CC3D_PPM1.hex

<img src="http://s8.hostingkartinok.com/uploads/images/2016/02/c98cfcf64df8a8a7645429dc7ac4c0ea.png" width="400" height="300" />

Продолжаем.
Если не хочется, чтобы самолет крутил двигателе при арминге, то включаем свитч "Don't spin the motors when armed".

Включаем GPS возможность и выбираем протокол.
![GPS and other settings](http://s8.hostingkartinok.com/uploads/images/2017/02/299f7c79a6293db997088e129a696caf.png)

Если GPS приемник принимает сигналы от количества спутников необходимых для 3D fix, то на вкладке GPS можно увидеть текущее нестонахождение ЛА и статистику GPS
![GPS tab](http://s8.hostingkartinok.com/uploads/images/2017/02/2db676b5f03d436480919b1cbc945fb5.png)

По умолчанию iNav не будет армиться без GPS fix, если функция GPS включена. Если хочется проверить что арм работает то можно отключить эту проверку в CLI: "set nav_extra_arming_safety = OFF". Не забываем ее включить обратно при реальных полетах!

Если у вас приемник PPM, то кроме всего прочего имеется возможность мониторить напряжение батареи, ток потребляемый в полете, RSSI приемника. Все эти опции присутствуют с правой стороны конфигуратора на закладке Configuration. Для CC3D необходим внешний делитель напряжения батареи 1:10. 
[TODO] добавить ссылку на делитель

###Настройка передатчика

Необходимо настроить (реверсировать при необходимости) в передатчике поведение каналов таким образом, чтобы при движении стиков на вкладке Receiver получалось следующее:

* Стик газа (Throttle) от себя - значение канала увеличивается
* Стик руля направления (Rudder) отклонятся вправо - значение канала увеличивается
* Стик руля высоты (Elevator) от себя - значение канала увеличивается
* Стик элеронов (Ailerons) отклонятся вправо - значение канала увеличивается

Кроме этого можно использовать саб-триммеры для получения нейтральных значений равных 1500us и расходов от 1000us до 2000us при движении стиков.

![Receiver](http://s8.hostingkartinok.com/uploads/images/2017/02/b2199bbbb760c7c7c1b3699c89cc4883.png)

На вкладке Modes настраиваются желаемые полетные режимы и их включение в зависимости от AUX каналов. Например трехпозиционный переключатель, на AUX1 можно настроить под такие полетные режимы:

* минимальное значение в канале - никакой режим не выбран - будет использоваться базовая стабилизация без удержания горизонта.
* среднее значение - Angle или Horizon.
* максимальное значение - RTH. Возврат домой со стабилизацией.

![Flight modes](http://s8.hostingkartinok.com/uploads/images/2017/02/60c42df3c50ead25347f0252b51f55da.png)

### Failsafe

Для подробностей о failsafe читаем [здесь](https://github.com/iNavFlight/inav/wiki/Failsafe)

Начиная с iNav 1.6 настройка failsafe стала простой и более чем прозрачной. Для работы этой функции необходимо следующее:
* настроить приемник так, чтобы он не выдавал никаких сигналов при выключенном передатчике
* или назначить на положение одного из AUX каналов режим Failsafe и сделать так, чтобы при выключенном передатчике этот канал приводил к срабатыванию Failsafe.

Не забываем установить желаемое поведение ЛА в режиме failsafe. На сриншоте внизу настроен возврат домой.

![Failsafe](http://s8.hostingkartinok.com/uploads/images/2017/02/f91f666e2b97dce17462bb6534592519.png)

### Motors

After this follow to the Motors tab, rock your plane and notice what levels are moving depending on PITCH, ROLL and YAW angles. You can remember it or write it down. ROLL - 4,5; PITCH - 3, YAW - 6.

![Motors tab](http://s8.hostingkartinok.com/uploads/images/2017/02/6996d5db9400c8d5330fc10bde0817a8.png)

Turn on your transmitter, switch to the Angle or Horizon flight mode and follow the Servos tab.

### Servo setup

![Servo tab](http://s8.hostingkartinok.com/uploads/images/2017/02/baafb90dc93d5553a945b684dd2f4ac8.png)

Here you need to be very attentive. In this tab you set up endpoints, neutral, rates and reverse for stabilization modes. Servo numbering in the tab starts from 0!

For the Elevator, tilt the plane's tail down, and the Elevator should go down. If the elevator goes up, then you need to set the Rate (the right-most drop down list) Servo 2 with negative sign.

Tilt the left wing down. Left Aileron should go down and right one should go up. If it is not so, then put negative Rate values for Servo 3 and Servo 4 (if your ailerons are connected by means of Y-cable, than you can change the settings for only one Servo or connect the Y-cable to other Servo out). 

Turn the tail to the left, and the Rudder should go to the left. Otherwise switch the Servo 5 Rate to negative.

After this stick movement should also move servos the correct way. (General rules: Elevator stick down - elevator goes up, Aileron stick to the left - left aileron is up, right aileron is down, Rudder stick to the left, rudder goes to the left)

Attention! all the endpoints, neutrals, trimmers should be done on this tab, not in transmitter!


###PID/PIFF Settings

The default PID settings that are set using Presets tab are a good starting point but usually you may need to chnge them if you want yor plane to fly really stable. Here are my PIFF settings for a small 800mm flying wing - EPP Rainbow. 
![My PID settings](http://s8.hostingkartinok.com/uploads/images/2017/02/317e88fbcaee882142291b81260a5e3d.png)

DigitalEntity wrote about the PIFF controller setup procedure the following, I have nothing to add:

If you have inflight adjustments - this will be easier for you. I tuned like this:

0) Fly ANGLE mode, LOS, calm day. Started with these PIFFs: P=5, I=10, D/FF = 20

1) Give hard roll command, watch how plane executes it. It should be smooth from start to finish, without (or with minimal) oscillation at the end of the roll, without much wobble. If it oscillates at the end of maneuver - reduce FF; if it starts fast, then slows down and after a moment pushes it further - that's indication of too low FF

2) Repeat for pitch

3) I dialed up FF as much as possible until I started to get oscillations at the end of maneuver and backed about 20%

4) If it doesn't reach commanded angle - increase I-gain (best verifiable with OSD indication for roll/pitch angles

5) Wait for some wind (to get some turbulence)

6) Dial up P to fight turbulence better. In ANGLE mode I+FF will keep aircraft nice and level, but P will improve turbulence handling. WARNING - increasing P will cause much more active servos and reduce their life expectancy.

### Recommended power layout

To prevent brownout its wise to power servos with one BEC and the flight controller + other equipment with another BEC.

This is one way to accomplish it: 

Glued a new row of pins onto the case of the flightcontroller, the must be connected together. (See the bottom of pins)

All servos and ESC is connected to flightcontroller, except positive wire which goes to the new row. (This line gets its power from the BEC in the ESC)

Another external BEC is connected at random positive and negativ pin on flight controller to power it, the receiver and GPS.

This way if one servo get stuck and draws alot of amps you shouldnt risk your flight system to power down.

![Connection Diagram](http://s13.postimg.org/5kpkb9ppz/Connection_Diagram.png)
![Real life example](http://s28.postimg.org/jjg5paz65/Real_life_example_power_supply.png)



### OSD setup
You need to upload [MWOSD](http://www.mwosd.com/) firmware to your minimOSD. You can find pretty straight forward install guide following the [link](https://github.com/ShikOfTheRa/scarab-osd/blob/master/OTHER/DOCUMENTATION/FirmwareFlashing.md). As usual you use Arduino IDE for global OSD config. All changes are done in the Config.h file

OSD HARDWARE settings:

`#define MINIMOSD`

CONTROLLER SOFTWARE

`#define CLEANFLIGHT`

AIRCRAFT/INSTALLATION TYPE settings

`#define FIXEDWING`

Serial speed settings

`#define BAUDRATE 115200`

The screenshot of the MWOSD configuration is shown below:
![MWOSD config](http://s8.hostingkartinok.com/uploads/images/2017/02/57085e4054b03a4ee52179224bc5f337.png)

Watch this demo video of the iNAV flight and RTH function:

[![iNAV on FT Duster](http://img.youtube.com/vi/GYd7mxGxNL8/0.jpg)](https://www.youtube.com/watch?v=GYd7mxGxNL8)

Good luck!