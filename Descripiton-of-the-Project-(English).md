The project is born in 2019 spontaneously initaly we had an idea to build a drone that is modify for different tasks. The first verison was build on arduino and it took an year to make prototype that was able to fly.However the problem was that just to make drone was used 29.5 KiloBytes of flash inside arduino. Of course there was a way to add more arduino boards , tape and super glue and hope that it will fly. But when we are talking about experiments with PID regulator or even adding artifical intelegence we are not talking about Arduino and Microprosseros anymore, now we are using at least Linux on board with megabytes of RAM! 

Стало ясно что надо переводить на что-то более мощное и тут под рукой лежала заказанная за 13 долларов Pi Zero ! Так и стало у дрона 512Mb Ram, и одно ядро! С железом мы разобрались быстро  сделали мозги на базе старого доброго MPU6050 и в качестве гироскопа и акселерометра и повесили pca9685 как PWM преобразователь ( в планах переходить на d-shot600) (В качестве движков были выбраны ready to sky 920kv рама : f450 регули simonk 30a ) ,Схема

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

