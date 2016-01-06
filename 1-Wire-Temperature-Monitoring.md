# Using 1-Wire for Temperature Monitoring
[Dallas Semiconductor's 1-Wire Protocol](http://playground.arduino.cc/Learning/OneWire)

## Setup

• [DS18B20 With BeagleBone: Easy One-wire Interface Temperature Monitoring](http://www.bonebrews.com/temperature-monitoring-with-the-ds18b20-on-a-beaglebone-black/)  
• [Secondary Guide](http://interactingobjects.com/ds18b20-temperature-sensor-on-a-beaglebone-black-running-ubuntu/)

## Taking a Temperature Reading:
The current temperature can be got by `cat`-ing the file.

    $ cat /sys/devices/w1_bus_master1/28-0000045d9d8a/w1_slave
    07 01 4b 46 7f ff 09 10 da : crc=da YES
    07 01 4b 46 7f ff 09 10 da t=16437
The last value (`t=16437`) is the temperature in Celsius (16.437°C).