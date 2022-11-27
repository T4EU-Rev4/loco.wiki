Welcome to the loco wiki!   

This Wiki describes the firmware in the folder Loco_01.  The other projects are more or less test programms.  

This software was intended to test the animations at the wagons as well as the entire setup with a MQTT-Broker. The definitions of the topics and the data transported in the payload is as simple as possible. We just use 2 Bytes in the payload called `_portA` and `_portB` according to the PCF8575 device used in some wagons.

This is a first version of a firmware on the ESP32, to fullfill the follwoing requirement:

- accept some commands from a MQTT-Server
- start and stop animations on different wagons of the train by MQTT-commands

### MQTT Broker
Any available MQTT broker should do the job. We test this with Mosquitto on Ubuntu (michael.tuxcity.de) and the public version of broker.emqx.io.

![Testbed architecture overview](https://github.com/T4EU-Rev4/loco/blob/main/Loco_01/Testbed.PNG)

Every location has some wagons of the train maybe with a loco. The loco ist the place, where the ESP resides. If there is no loco, the ESP will be placed in one of the wagons.

Every wagon in the train is built by an other nation so it makes sense to address the wagons in the train also by the two letter country code. In Germany, for example, we have a wagon from Denmark, so the adress of this wagons is DK.

Our train looks like this

![Example for a train](https://github.com/T4EU-Rev4/loco/blob/main/Loco_01/Train.PNG)

A message adressed to the wagon from Italy in the showcase located in Germany should be adressed like:   
`T4EU/DE/IT`

The payload can be the 2 octetts according to the two bytes of the PCF8575 port expander, seperated by a semicolon.  
Example:  `1;7`

To keep things as simple as possible, there is no special encoding like json, xml or other, just plain ASCII.  
**Note:**  A maximum of 8 wagons can use this port expander, because there are no more adresses available on the I2C-Bus for these device. All other wagons should use a microcontroller, where this problem does not exist.  

After receiving a message, the firmware translates the 2-letter-countrycode into a 16bit value by this rule:
`(ASCII-Code of the first letter << 8) || (ASCII-Code of the second letter)`
This value is stored in the variable `wagon`.

Inside the code, there is a mapping `wagon` -> I2C bus adress. This assignment is individual for each showcase and will normally not change after setup. It is hard coded.  

You can find and change this assignment in the file `wagon.cpp`. The structure `TWagon` keeps track of this.

#### Meaning of the payload
The two bytes are named `_portA` or `cmd` and `_portB` or `val`, separated by a semicolon like this:   `1;30`  
where `_portA` or `cmd` is `1` and `_portB` or `val` is `30` having the following predefined meaning.

|cmd|val| Meaning |
|---|---|---|
| 1 | 0 | Start an animation at the adressed wagon.  The method `start( val )` is called.   A value of 0 means no time limit. Animation will run until it is stopped.  Values in the range from 1..255 means the period of time in seconds for the animation to run. |
| 3 | dc | Stop a running animation at the adressed wagon.  The method `stop()`is called.   Value is ignored an can be of any number. |
| 0,2,4..255| 0.255 | All the other values are given to the method `command( cmd, val )` of the animation. The microcontroller there is responsible for the interpretation of these values. |

![Classes overview](https://github.com/T4EU-Rev4/loco/blob/main/Loco_01/Main_Classes.PNG)

Already 3 simple animations for a PCF8575, fully equipped with 16 Leds are already available.  

| Class | Behavior |
|---|---|
| TAnimationUpDown | PortA count up from 0..255 while PortB counts down. |
| TAnimationBlink | High nibble is set to 1, low nibble is set to 0. Each call to `animate()'  will flip this so you will see the Leds blinking. |
| TAnimationKnightRider | This animation creates one bit running trough all the 16 LEDs one after the other and all the way back.   Like the classic Knight Rider... |




### Animations
The devices PCF8575 are just port expanders with no processing capabilities. So any animations using this devices must run on the ESP controlling these devices. To keep the code readable, we build some kind of a framework, where the different animations can be put in own classes derived from the basic animation class TAnimationBasic. Due to the PCF8575, there are two bytes available named `_portA` and `_portB`. These two bytes are transfered to the desired I2C device, so set the bits in this two byte accordingly.


There a three virtual methods to implement:  
**beforeStart()**  
This method is called once, befor an animation starts. Do all the prerequisits and initalizations here.   

**afterStop()**   
This is the place to clean up the animation, eg. stop motors, switch off any Led and so an. It ist called once when animation stops.   

**animate()**   
This method will do the whole job of animation. It is called every 100ms.    


![main classes](./loco_01/Classes_Main.PNG)