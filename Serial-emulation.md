# Эта страница посвящена устройству serial коммуникаций (симулирующихся через stdin-stdout, есессно)
## Концепция Serial в Arduino
В Arduino Serial представляет собой экземпляр класса HardwareSerial, объявленный в файле [HardwareSerial.h](https://github.com/arduino/ArduinoCore-avr/blob/master/cores/arduino/HardwareSerial.h). 

Имеет 2 буфера: 
- byte _rx_buffer[64]
- byte _tx_buffer[64]

типа byte (тип не представлен в c++, эквивалентен `unsigned char` ~ `uint_8`)

**_rx_buffer** — заполняется по прерываниям о приходе в serial байт, опусташается программно спомощью функции `int read()`

Имеет 2 индекса: **_rx_buffer_head** и **_rx_buffer_tail** указывающих соответственно **индекс последнего байта** и **индекс первого байта** добавленного в буффер (в хронологическом порядке). Реализуется принцип FIFO. При чтении из буффера спомощью `read()` возвращается элемент `_rx_buffer[_rx_buffer_tail]` и **_rx_buffer_tail** сдвигается на 1 вперёд, при [записи прирываниями](https://github.com/arduino/ArduinoCore-avr/blob/master/cores/arduino/HardwareSerial_private.h) `void _rx_complete_irq()` записывает элемент `_rx_buffer[_rx_buffer_head]` и **_rx_buffer_head** сдвигается на 1 вперёд. При этом индексы берутся по модулю 64, поэтому края массива **_rx_buffer** "как бы склеены" и индексы выходя за край "перескакивают в начало".


**_tx_buffer** — заполняется программно спомощью функции `size_t write(uint_8 c)`, опусташается по прерываниям о готовности serial послать байт

Всё полностью аналогично _rx_buffer, только индексы: **_tx_buffer_head** и **_tx_buffer_tail**, а функции `write()` и исполняемая [по прерываниям](https://github.com/arduino/ArduinoCore-avr/blob/master/cores/arduino/HardwareSerial.cpp) `void _tx_udr_empty_irq()` поменяны местами относительно `read()` и `_rx_complete_irq()`.