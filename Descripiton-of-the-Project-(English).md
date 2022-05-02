The project is born in 2019 spontaneously initaly we had an idea to build a drone that is modify for different tasks. The first verison was build on arduino and it took an year to make prototype that was able to fly.However the problem was that just to make drone was used 29.5 KiloBytes of flash inside arduino. Of course there was a way to add more arduino boards , tape and super glue and hope that it will fly. But when we are talking about experiments with PID regulator or even adding artifical intelegence we are not talking about Arduino and Microprosseros anymore, now we are using at least Linux on board with megabytes of RAM! 

There was 100% sure that we need change our board to something more powerful, that arduino. And I found in my table Raspberry PI Zero that i bought recenly for 13$, and we make desition to drone have RPI Zero as an main controller.


 The Raspberry Pi has an 512Mb of RAM and one core of ARM CPU, however the only mini-computer is not enoguht to make drone fly, so the discution about the IMU sensors was begin. Solution was found quickly, the classical MPU6050 module , because is it popular and cheap.
Next problem we faced was that RPI Zero has only two PWM outputs, whereas our project requred at least 4. So we take PCA9685 as PWM convertor that was connected to RPI  using i2c and pwm to motors. Also the frame and the motors was requred, so we choosen, ReadyToSky 920kv ,Simonk 30A and F450 frame.


С  Софтом у нас все сложнее, так как софт изначально написан на С++ , причем под Arduino и там много platform-dependent code  , это надо было  портировать на Raspberry Pi Zero! В качестве языка программирования был выбран Rust ! Как очень известный язык программирования да и довольно быстрый в runtime! (Шутки про питон вошли в чат ). Наш код Мы не скрываем того что по сути наш код это порт однако в планах переработать кучу мест в коде ! YMFC-AL/YMFC-32

Однако остался нерешенным вопрос  об ОС на дроне, ответ нашли быстро Raspberry Pi Lite OS однако скоро стало понятно что данная ОСь избыточна и слишком прожорлива к тому же не умеет Real Time! Поэтому вооружившись buildroot и мануалами собрали свой вариант Linux , который нас полностью устраивает.  (Питон там тоже есть не переживайте)

Подробнее можно ознакомится PiElectricsEaglesOS

На реальных тестах стало понятно что так просто оно не взлетит и надо более подробно анализировать что происходит в полете и строить графики и обрабатывать инфу с сенсоров! Следовательно нужен софт который будет это делать , сначала это был просто скрипт на питоне, потом прога на питоне и все это выросло в то что видете сейчас! Технически там сложного ничего нет, просто читать текстовые файлы и обрабатывать их и просто строить графики с возможностью прогнать плагинами!

И сейчас главный демон с которым мы боремся это вращение по оси рысканья , которая сводит на нет рабочую систему стабилизации!

А еще мы любим белок ) ))

Если вас заинтересовало то можете :

Залезть на наш сайт почитать там

Подписатся на наш инстаграм ( там не только дроны , но и белки )  @electricseagles2020

Изучить наш код и может даже добавить что-то от себя https://github.com/Electrics-Eagles/PiElectricsEagles-dev

Помочь с дизайном ) Developing Logging system.pdf

А так же можете изучить наши две работы: Electrics Eagles Report_compressed.pdf

Будем очень благодарны если сможете посмотреть на логи вот тут : https://github.com/Electrics-Eagles/ElectricsEagles-Log-Collection и используя наш софт посмотреть на графики опытным  глазом и подсказать что-то!

