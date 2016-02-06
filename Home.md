Welcome to the IoT-Ralli-Vempain wiki!
TBD...

# Hardware 
## Wiring diagram
## HW selections
### MCU: Arduino Mega2560
### Wifi-bridge: ESP8266-01
### Motor driver: L298N
### Motors
### Sensor: hc-sr04, measuring distance
### Sensor: DHT11, measuring Temperature and Humidity
## Arduino HW drivers
## esp8266 firmware
### esp-link
# Interfaces
## Arduino - esp serial bridge
## json format
### Sensor format
* DHT 11 sensor reports:
* as example 1st part of data is temperature 22°C and 2nd part humidity 36 
_{"sensor":"temp_hum"}:[22.00,36.00]}_
### json command formats
*** Controlling lights:**
* note that pins 13-11 only supported
* e.g pin 12 on, not blinking 
_{"command":"lights","data":[12,1,0]}_
* e.g pin 12 on, blinking with 500 ms delay 
_{"command":"lights","data":[12,1,500]}_
*** Controlling motor:**
* e.g json format: 
`{"command":"drive","mdata":[1,150,500]}`
* where course is forward, speed value is 150 and 500 ms driving period
* Speed range 100 - 255 is recommended for this setup
* Example json formats 
* drive forward:  
`_{"command":"drive","mdata":[1,100,500]}_`
* drive backward: 
`_{"command":"drive","mdata":[2,100,500]}_`
* turn right, direction forward: 
`_{"command":"drive","mdata":[1,100,500]}_`
* turn left, direction forward: 
`_{"command":"drive","mdata":[1,100,500]}_`
* full stop:  
_{"command":"drive","mdata":[,,]}_
## http interface
### reading sensor data through the esp8266 serial bridge
### control robot through the esp8266 by using http post 
**Controlling lights:**
`_{"command":"lights","data":[12,1,0]}_`
* e.g curl via esp-link >
_#curl -i -X POST http://192.168.0.171/console/send?text=%7B%22command%22%3A%22lights%22%2C%22data%22%3A%5B12%2C1%2C0%5D%7D_
* UTF-8 encoder tool http://meyerweb.com/eric/tools/dencoder/
** Controlling motor:**
e.g json format 
`_{"command":"drive","mdata":[1,150,500]}_`
e.g curl via esp-link >
_#curl -i -X POST  http://192.168.0.171/console/send?text=%7B%22command%22%3A%22drive%22%2C%22mdata%22%3A%5B1%2C150%2C500%5D%7D_
# API description
## Sensor data: json format
* DHT11
`_{"sensor":"temp_hum"}:[<integer: temperature celcius>,<integer: humidity>]}_`
## Robot control: json format
* Lights
`_{"command":"lights","data":[<integer: arduino pin nr>,<integer: on=1, off=0>,<integer: blinking interval delay ms]}_`
* Drive
`_{"command":"drive","mdata":[<integer: 1= forward, 2 = backward, 3 = turn right, 4 turn left, 0 = stop>,<integer: speed range 0-255 (recommeded range 100-255)>, <integer: driving period ms>]}_`