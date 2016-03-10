# Welcome to the IoT-Ralli-Vempain wiki!

## 1. Interfaces
### 1.1 Arduino Mega2560 - esp8266 serial bridge 

Communication between esp8266 and Arduino is based on UART serial port.
Arduino Mega Serial1 (pins D18-19) are connected to esp UART serial port (pins UTXD-URXD). The communication bridge is bidirectional.
Arduino is sending json formated reports to the esp unit and receiving the json formated data feed for robot controlling purposes.    

This sample code is powered by json string parser library by [Benoit Blanchon.](https://github.com/bblanchon/ArduinoJson)
> `Json parser lib `    
> `Copyright Benoit Blanchon 2014-2016, MIT License`      
> `Arduino JSON library: https://github.com/bblanchon/ArduinoJson`       
> `#include <ArduinoJson.h>`    
 



**Examples of json string formats and usage:**    

**Sensors:**   

* DHT 11 sensor report:    
`{"sensor":"temp_hum","time":"2000/1/1:4:28:32"}:[22.00,36.00]}`_-> e.g. 1st part of data is temperature 22°C and 2nd part humidity 36_   

* RFID sensor report:   
`{"sensor":"rfid"}:["99178202247"]}`_-> e.g RFID card NUID number:_    

* Distance sensor report:   
`{"sensor":"distance","time":"2000/1/1:4:28:32"}:[20]}`_-> e.g 20 cm distance has measured:_    

* Edge sensor report:   
`{"sensor":"edge","time":"2000/1/1:4:28:32"}:[1,0]}`_-> e.g left sensor has hit the edge:_     

**Controlling:**  


* Controlling lights: _(note that pins 13-11 only supported)_    
`{"command":"lights","data":[12,1,0]}`_-> e.g pin 12 is _on, not blinking:_    
`{"command":"lights","data":[12,1,500]}`_-> e.g pin 12 is _on, blinking with 500 ms delay:_    

* Controlling mobility:    
`{"command":"drive","mdata":[1,150,500]}`_-> e.g json format:_     
_where course is forward, speed value is 150 and 500 ms driving period. The speed range 100 - 255 is recommended for this setup_    

* More examples for robot mobility controlling:    
`{"command":"drive","mdata":[1,100,500]}`_-> drive forward:_     
`{"command":"drive","mdata":[2,100,500]}`_-> drive backward:_    
`{"command":"drive","mdata":[3,100,500]}`_-> turn right, direction forward:_    
`{"command":"drive","mdata":[4,100,500]}`_-> turn left, direction forward:_    
`{"command":"drive","mdata":[,,]}`_-> full stop:_    

**JSON string format description:**    

* Sensor data formats:    
_DHT11 reports:_    
`{"sensor":"temp_hum","time":"[format YYYY/M/D:H:M:S]"}:[<integer: temperature celcius>,<integer: humidity>]}` 
_RFID reports:_    
`{"sensor":"rfid"}:["<string: DEC value>"]}`   
_Edge reports:_     
`{"sensor":"edge""time":"[format YYYY/M/D:H:M:S]"}:[<integer: left value 1/0>, <integer: right value 1/0>]}`  
_Distance reports:_     
`{"sensor":"distance""time":"[format YYYY/M/D:H:M:S]"}:[<integer: distance in centimeters, max value 51 cm]}`   

* Controlling formats:     
_Controlling lights:_    
`{"command":"lights","data":[<integer: arduino pin nr>,<integer: on=1, off=0>,<integer: blinking interval delay ms]}`    
_Controlling mobility:_    
`{"command":"drive","mdata":[<integer: 1= forward, 2 = backward, 3 = turn right, 4 turn left, 0 = stop>,<integer: speed range 0-255 (recommeded range 100-255)>, <integer: driving period ms>]}`    

### 1.2 HTTP interface 

This http interface in this setup is located on the esp-wifi unit. The hardware is based on model esp8266-01. The esp firmware is powered by the [esp-link](https://github.com/jeelabs/esp-link).

**Reading Arduino sensor data from the esp8266 http interface:**   
   
The esp8266 wifi unit is configured to bridge mode to bypass received serial events from arduino through the tcp-ip port 23.   
_e.g: `<esp8266.hostname>:23`. The events can be received by listening the post 23 by e.g telnet._    

**Controlling robot through the esp8266 by using http post commands:**    

Arduino is receiving control commands through the esp-link specific serial console interface. The json strings need to be encoded to UTF-8 format.   

* Description: `http://<esp.hostname>/console/send?text=<json string in UTF-8 format>`

UTF-8 encoders:
> http://meyerweb.com/eric/tools/dencoder/   
> http://www.cafewebmaster.com/online_tools/utf8_encode    
> https://mothereff.in/utf-8    
> w3schools: http://www.w3schools.com/tags/ref_urlencode.asp   

Examples:    

> as example: controlling lights, json string: `{"command":"lights",data:[12,1,0]}`    
> the corresponding curl command:`#curl -i -X POST http://192.168.0.171/console/send?text=%7B%22command%22%3A%22lights%22%2Cdata%3A%5B12%2C1%2C0%5D%7D`   
 
> as example: controlling motors, json string: `{"command":"drive",mdata:[1,150,500]}`    
> the corresponding curl command:`#curl -i -X POST  http://192.168.0.171/console/send?text=%7B%22command%22%3A%22drive%22%2Cmdata%3A%5B1%2C150%2C500%5D%7D`    