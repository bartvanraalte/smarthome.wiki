
***
Welcome to the smarthome wiki!

# HomeAssistant
HomeAssistant is the central controller of my smarthome.

# Devices
## Heatpump: 
* Based on https://github.com/esphome/esphome/pull/4453

## Airco
* Outdoor unit: Mitsubishi Electric MXZ-5F102
* Indoor units: 5x Mitsubishi Electric MSZ-EF25VGK

Planning to replace the Mitsubishi wifi-module (MAC-567IF-E) of indoor units with a diy ESPHome board.

Need to investigate if we can monitor the outdoor unit.

## Ventilation
Itho HRU eco 300 duo-zone

Using Itho Wifi to monitor the unit: https://github.com/arjenhiemstra/ithowifi

## Quooker
Want to be able to turn heating element of Quooker off when energy price it high. Should be possible, because the Quooker Powerswitch (https://www.quooker.nl/powerswitch-31-253-03-1.html) is also doing this. Need to figure out how that works.

Or possible to control/monitor via another way?

Links:
* https://gathering.tweakers.net/forum/list_messages/2118534

## Room temperature contol
Uponor Smatrix Wave controller Pulse X-265

The "Uponor Smatrix Interface Pulse com R-208" module connects the X-265 to the Uponor cloud and has a local API. This module costs more than 200,- euro's.

We can also hook straight into the RS484/Modbus like bus with ESPHome.

Links:
* https://www.eevblog.com/forum/projects/figuring-out-an-rs485-protocol
* https://stackoverflow.com/questions/70583624/serial-communication-with-uponor-smatrix-base-x-245

## Cat feeder
Currently connected to Tuya cloud. Would like to replace with own software. Maybe it is possible to flash different firmware on the chip.

## Lights:
Philips Hue

