Welcome to the loco wiki!   

This Wiki describes the firmware in the folder Loco_01.  The other projects are more or less test programms.  

This software was intended to test the animations at the wagons as well as the entire setup with a MQTT-Broker. The definitions of the topics and the data transported in the payload is as simple as possible. We just use 2 Bytes in the payload called `_portA` and `_portB` according to the PCF8575 device used in some wagons.

This is a first version of a firmware on the ESP32, to fullfill the follwoing requirement:

- accept some commands from a MQTT-Server
- start and stop animations on different wagons of the train by MQTT-commands

MQTT Broker
Any available MQTT broker should do the job. We test this with Mosquitto on Ubuntu (michael.tuxcity.de) and the public version of broker.emqx.io.

![Testbed architecture overview](https://github.com/T4EU-Rev4/loco/blob/main/Loco_01/Testbed.PNG)

Every location has some wagons aof the train maybe with a loco. The loco ist the place, where zhe ESP resides. If there is no loco, the ESP will be placed in one of the wagons.

Every wagon in the train is built by an other nation so it makes senso to adress the wagons in the train also by the two letter country code. In Germany, for example, we have a wagon from Denmark, so the adress of this wagis is DK

Our train looks like this

![Example for a train](https://github.com/T4EU-Rev4/loco/blob/main/Loco_01/Train.PNG)

Animations
The devices PCF8575 are just port expanders with no processing capabilities. So any animations using this devices must run on the ESP controlling these devices. To keep the code readable, we build some kind of a framework, where the different animations can be put in own classes derived from the basic animation class TAnimationBasic. Due to the PCF8575, there are two bytes available named `_portA` and `_portB`. These two bytes are transfered to the desired I2C device, so set the bits in this two byte accordingly.


There a three virtual methods to implement:  
**beforeStart()**  
This method is called once, befor an animation starts. Do all the prerequisits and initalizations here.   

**afterStop()**   
This is the place to clean up the animation, eg. stop motors, switch off any Led and so an. It ist called once when animation stops.   

**animate()**   
This method will do the whole job of animation. It is called every 100ms.    


![main classes](./loco_01/Classes_Main.PNG)