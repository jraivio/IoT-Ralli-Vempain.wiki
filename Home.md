Welcome to the IoT-Ralli-Vempain wiki!
TBD...
# Interfaces
## Arduino - esp serial bridge
## json format
### Sensor format
* DHT 11 sensor reports:
* as example 1st part of data is temperature 22°C and 2nd part humidity 36 
`{"sensor":"temp_hum"}:[22.00,36.00]}`
### json command formats:

** Controlling lights:**

* note that pins 13-11 only supported
* e.g pin 12 on, not blinking:  
`{"command":"lights","data":[12,1,0]}`
* e.g pin 12 on, blinking with 500 ms delay: 
`{"command":"lights","data":[12,1,500]}`

** Controlling motor:**

* e.g json format: 
`{"command":"drive","mdata":[1,150,500]}`
* where course is forward, speed value is 150 and 500 ms driving period
* Speed range 100 - 255 is recommended for this setup
* Example json formats:
* drive forward:  
`{"command":"drive","mdata":[1,100,500]}`
* drive backward: 
`{"command":"drive","mdata":[2,100,500]}`
* turn right, direction forward: 
`{"command":"drive","mdata":[1,100,500]}`
* turn left, direction forward: 
`{"command":"drive","mdata":[1,100,500]}`
* full stop:  
`{"command":"drive","mdata":[,,]}`
## http interface
### reading sensor data through the esp8266 serial bridge
### control robot through the esp8266 by using http post 
**Controlling lights:**
`{"command":"lights","data":[12,1,0]}`
* e.g curl via esp-link:
`#curl -i -X POST http://192.168.0.171/console/send?text=%7B%22command%22%3A%22lights%22%2C%22data%22%3A%5B12%2C1%2C0%5D%7D`
* UTF-8 encoder tool http://meyerweb.com/eric/tools/dencoder/
** Controlling motor:**
e.g json format 
`{"command":"drive","mdata":[1,150,500]}`
e.g curl via esp-link:
`#curl -i -X POST  http://192.168.0.171/console/send?text=%7B%22command%22%3A%22drive%22%2C%22mdata%22%3A%5B1%2C150%2C500%5D%7D`
# API description
## Sensor data:
* DHT11: 
`{"sensor":"temp_hum"}:[<integer: temperature celcius>,<integer: humidity>]}`
## Robot control:
* Lights:  
`{"command":"lights","data":[<integer: arduino pin nr>,<integer: on=1, off=0>,<integer: blinking interval delay ms]}`
* Drive: 
`{"command":"drive","mdata":[<integer: 1= forward, 2 = backward, 3 = turn right, 4 turn left, 0 = stop>,<integer: speed range 0-255 (recommeded range 100-255)>, <integer: driving period ms>]}`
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
`{"sensor":"temp_hum"}:[22.00,36.00]}`
### json command formats:

** Controlling lights:**

* note that pins 13-11 only supported
* e.g pin 12 on, not blinking:  
`{"command":"lights","data":[12,1,0]}`
* e.g pin 12 on, blinking with 500 ms delay: 
`{"command":"lights","data":[12,1,500]}`

** Controlling motor:**

* e.g json format: 
`{"command":"drive","mdata":[1,150,500]}`
* where course is forward, speed value is 150 and 500 ms driving period
* Speed range 100 - 255 is recommended for this setup
* Example json formats:
* drive forward:  
`{"command":"drive","mdata":[1,100,500]}`
* drive backward: 
`{"command":"drive","mdata":[2,100,500]}`
* turn right, direction forward: 
`{"command":"drive","mdata":[1,100,500]}`
* turn left, direction forward: 
`{"command":"drive","mdata":[1,100,500]}`
* full stop:  
`{"command":"drive","mdata":[,,]}`
## http interface
### reading sensor data through the esp8266 serial bridge
### control robot through the esp8266 by using http post 
**Controlling lights:**
`{"command":"lights","data":[12,1,0]}`
* e.g curl via esp-link:
`#curl -i -X POST http://192.168.0.171/console/send?text=%7B%22command%22%3A%22lights%22%2C%22data%22%3A%5B12%2C1%2C0%5D%7D`
* UTF-8 encoder tool http://meyerweb.com/eric/tools/dencoder/
** Controlling motor:**
e.g json format 
`{"command":"drive","mdata":[1,150,500]}`
e.g curl via esp-link:
`#curl -i -X POST  http://192.168.0.171/console/send?text=%7B%22command%22%3A%22drive%22%2C%22mdata%22%3A%5B1%2C150%2C500%5D%7D`
# API description
## Sensor data:
* DHT11: 
`{"sensor":"temp_hum"}:[<integer: temperature celcius>,<integer: humidity>]}`
## Robot control:
* Lights:  
`{"command":"lights","data":[<integer: arduino pin nr>,<integer: on=1, off=0>,<integer: blinking interval delay ms]}`
* Drive: 
`{"command":"drive","mdata":[<integer: 1= forward, 2 = backward, 3 = turn right, 4 turn left, 0 = stop>,<integer: speed range 0-255 (recommeded range 100-255)>, <integer: driving period ms>]}`