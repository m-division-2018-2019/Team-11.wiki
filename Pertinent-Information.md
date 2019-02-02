  #  Gesture controlled bot
 ## Introduction
 A _gesture controlled robot_ is a kind of robot which functions depending upon the signals given through hand gestures.Here one only needs to move  hand to _control_ robot._Interacting_ with the devices in 3Dspace is a special,almost a surreal kind of feeling and applications for gesture based input are limitless.    
Gesture based robots can use different technologies viz. _Accelerometer based sensing_ (wired and wireless) or _PIR Sensor/ ultrasonic sensor based_  or _image_ _processing._[1]
***

 The **applications of gesture controlled bot** are:                     
*  Gesture controlled face recognition  
*  Gesture controlled automatic door opening system                                               
*  Hand gesture controlled robot for military purpose
*  Gesture controlled toy
*  Gesture based home automation system

***
## Gesture Controlled Face Recognition
![](https://support.apple.com/library/content/dam/edam/applecare/images/en_US/iOS/ios12-iphone-x-face-id-hero.jpg)

Fig [3]

|Sl.No.| __Electronic__ components used|Working principle identified|Links|remarks|
|------|---------------------------------------------------------------------------------|----|-----|--|
|1|Time of flight sensor|This sensor detects motion and senses presence. Once this sensor picks up motion it kick starts the other sensors|https://www.eetimes.com/document.asp?doc_id=1332274&page_number=1||
|2| Dot projector|Projects infrared dots on the face to map depth and other features of the face in 3D|https://www.eetimes.com/document.asp?doc_id=1332274&page_number=1|A dot projector projects almost 30000 invisible dots on your face as an array of 173x173 dots.|
|3| Infrared camera|Picks up information from the dots of the dot projector|https://www.eetimes.com/document.asp?doc_id=1332274&page_number=2|It catches the reflections of the dots and sends the data with with the depth and feature of the face is calculated|
|4| Flood Illuminator|Helps to illuminate the picture being taken by the camera|https://www.eetimes.com/document.asp?doc_id=1332274&page_number=2|this thing is the reason that you can achieve brilliant blurred background in your photos|
|5| camera|Used to capture picture|https://www.eetimes.com/document.asp?doc_id=1332274&page_number=2|7 mega pixel f/2.2 1080p HD at 30 fps|
|6|processor|there are different processors for different companies. apple uses the A12 bionic processor's neural network that translates all the data recieved by the sensors into complex algorithms.|https://www.macworld.com/article/3225406/iphone-ipad/face-id-iphone-x-faq.html|think of it this way. the processor makes your face the key and then creates a really complex math problem around that key|

## In depth analysis of application
The entire setup that is the collection of all of these sensors is called the "True Depth Camera system". From a security point of view it is much safer than fingerprint powered TouchID. it has an estimated failure rate of 1 in 1000000 attempts, whereas TouchID has a failure rate of 1 in 50000.All the face recognition data is stored locally on the device itself. when the device is locked all the data is wrapped up and the key is sent to the face recognition subsystem.When the faceID recognizes your face it gives the key to the device and your device is unlocked.The cost of an iPhone X where all of these components are used is 89999 rupees. the cost of the individual parts is not exactly know but can be estimated at about 30000 rupees. Apart from the obvious safety applications gesture based face recognition can be used for some fun activities as well like
## 1. Animoji

![](https://images.idgesg.net/images/article/2017/09/animoji-iphone-x-100735945-large.jpg) 

fig[4]

## 2. Augmented Reality

![](https://i2.wp.com/anith.com/wp-content/uploads/2017/09/pokemon-go-developer-says-iphone-x-barely-scratches-the-surface-for-ar.png?fit=1200%2C630&ssl=1)

fig[5]


***

## Gesture controlled automatic door opening system

Probably the one of the most boring things in the world is to open doors. Especially if you are in a supermarket and you have bought 64 water melons(i don't know why) and are holding them in your hands(somehow); how do you open the door. Or you are rushing to the hospital and you are on a wheelchair, it's difficult. Automatically opening doors detect motion in front of them and open thus allowing the person to enter. These systems can employ various sensors like PIR Sensors or ultrasonic sensors or even pressure sensors. We have taken one such Arduino and PIR sensor based project.

![](https://www.gu-automatic.de/wAssets/img/produkte/schiebetueren/weblication/wThumbnails/hmfft_00-c25ddd30bc38fc9g79de649edb12baa4@min640.jpg)

### Hardware used: 

|sl no.|Electrical components|Mechanical components|Image|Working|Links|Remarks|
|-|-|-|-|-|-|-|
|1.|Arduino UNO|-|![](https://www.robotistan.com/arduino-uno-r3-clone-with-usb-cable-usb-chip-ch340-21282-27-B.jpg)|This is a microcontroller that recieves the data from the PIR sensor and sends output signals accordingly to the motor driver|https://www.elprocus.com/automatic-door-opening-system-project-circuit/|The arduino can recieve sgnals in **Analog** or **Digital**. Analog means that it can take multiple values whereas digital has only two values **High** and **low**|
|2.|PIR Sensor|-|![](https://www.electronicshub.org/wp-content/uploads/2018/01/Arduino-PIR-Sensor-Tutorial-PIR-Sensor-1.jpg)|There are two slots filled with IR sensitive material inside the PIR sensor. When there is no movement in front of the sensor both the slots recieve the same amount of radiations so the differential output is zero. When there is movement one of the slots receives more radiations than the other and thus the differential output is positive or negative as a result of which the door either opens or closes | https://www.electronicshub.org/automatic-door-opener-using-arduino/|PIR stands for Passive InfraRed which means that this sensor does not actually emit infrared radiations it just senses the radiations coming from other objects. Any object that is above -273 degrees Celsius(absolute zero) emits infrared rays. The PIR sensor can have a range of 7 metres and a viewing angle of 110 degrees. |


***

## Hand gesture controlled robot for military purpose

|Sl.No.|Electronic components used| Mechanical components used | Working principle | Links |
|------|----------|------|-------------------|-------|
| 1.| Arduino Nano | - |The data is captured by the Arduino, which then transmits a corresponding data to the Encoder, based on the orientation of the MPU6050 Sensor.| https://www.electronicshub.org/hand-gesture-controlled-robot/|
| 2. |MPU6050 Accelerometer/Gyroscope Sensor | -| Captures databased on the orientation of the MPU6050 Sensor.   | https://www.electronicshub.org/hand-gesture-controlled-robot/|
| 3.| HT-12E Encoder IC|-| Converts the 4-bit parallel data into serial data in order to transmit over RF link.|https://www.electronicshub.org/hand-gesture-controlled-robot/|
| 4.| HT-12D Decoder IC|-|Converts the serial data received by the RF Receiver into 4-bit parallel data. This parallel data can be used to drive the motors.|https://www.electronicshub.org/hand-gesture-controlled-robot/|
| 5.| 434 MHz RF Transmitter and Reciever|-| The transmitter part will continuously monitor the MPU6050 sensor.The RF Receiver receives the serial data and transmits it to the Decoder IC. |https://www.electronicshub.org/hand-gesture-controlled-robot/|
| 6.|-| DC Motors |Whenever a current carrying conductor is placed in a magnetic field, it experiences a mechanical force| https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html |

![](https://www.electronicshub.org/wp-content/uploads/2015/12/Hand-Gesture-Controlled-Robot-Image-4.jpg)

 Fig [6] - **Transmitter Block Diagram** 


![](https://www.electronicshub.org/wp-content/uploads/2015/12/Hand-Gesture-Controlled-Robot-Image-5.jpg) 

Fig [7] - **Receiver Block Diagram**

***

|Sl.No|  _Electronic_ components used|Working principle identified|Links|
|-----|---------------------------------------|----------------------------|-----|
|1.|  Arduino Uno|An open-source electronics platform based on easy-to-use hardware and software.|https://www.arduino.cc/en/guide/introduction     | 
|2.| LED| When a suitable voltage is applied to the leads, electrons are able to recombine with electron holes within the device, releasing energy in the form of photons. | https://www.toppr.com/bytes/principles-of-led/ |
|3.|Integrated circuit| Decoder IC is associated with receiver.It converts serial data recieved by the link into parallel data.Address pins of encoder must be matched with address pins of decoder. Both the address pins must be ground | https://www.electronicshub.org/hand-gesture-controlled-robot/ed. |                                
|4.| Resistor|Ohm's Law:the current through a conductor between two points is directly proportional to the voltage across the two points.|https://en.wikipedia.org/wiki/Ohm%27s_law |
***
|Sl.No| _Mechanical_ components used|Working principle identified|Links|
|-----|------------------------------|----------------------------|-----|
|1.| Accelerometer|At any point in space according to equivalence principle there exist a local inertial frame and an accelerometer measures the acceleration relative to that frame|https://en.wikipedia.org/wiki/Accelerometer|
|2.|Gyroscope| It is a spinning wheel or disc in which the axis of rotation is free to assume any orientation by itself. When rotating, the orientation of this axis is unaffected by tilting or rotation of the mounting, according to the conservation of angular momentum. | https://en.wikipedia.org/wiki/Gyroscope|
***

## Gesture controlled smart home
![](https://user-images.githubusercontent.com/47135294/52074202-5d84ce80-25af-11e9-82ea-ffb558304c48.jpg)

Fig  [8]

 |Sl.no|  _electronic_ componenets used|Mechanical componenets|Working principle|Link|
 |------|-------------------------------------|---------------------------------|------------------------------|--------|
 |1|Myo gesture control armband|-|It measures electrical activity from your muscles to detect five gestures made by your hands and it transmits the information over a Bluetooth smart connection to communicate with compatible devices|https://www.hackster.io/joaquim_silveira/gestured-controlled-smart-home-871ddf|
 |2|Arduino MKR1000|-|A piece of software or IDE that runs on your computer,used to write and upload computer code to the physical board|  https://www.hackster.io/joaquim_silveira/gestured-controlled-smart-home-871ddf|
 |3|-|DC motor|Whenever an current carrying conductor is placed in a conductor,it experiences a mechanical force|    https://www.hackster.io/joaquim_silveira/gestured-controlled-smart-home-871ddf|
# References

[1] https://www.roboversity.com/resources/What-is-gesture-based-robots

[2] https://create.arduino.cc/projecthub/projects/tags/gesture

[3] https://support.apple.com/en-jo/HT208109

 
[4] https://www.electronicshub.org/hand-gesture-controlled-robot/


[5] https://www.electronicshub.org/hand-gesture-controlled-robot/ 


[6] https://www.google.com/search?q=images+of+gesture+controlled+robot&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjvk9HM_pXgAhWIPY8KHZpYAgMQ_AUIDigB&biw=1396&bih=686#imgrc=gxj1yLDlk59UqM:


[7]

***
