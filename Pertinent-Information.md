 #  Gesture controlled bot
 ## Introduction
 A _gesture controlled robot_ is a kind of robot which functions depending upon the signals given through hand gestures.Here one only needs to move  hand to _control_ robot._Interacting_ with the devices in 3Dspace is a special,almost a surreal kind of feeling and applications for gesture based input are limitless.    
Gesture based robots can use different technologies viz. _Accelerometer based sensing_ (wired and wireless) or _PIR Sensor/ ultrasonic sensor based_  or _image_ _processing._[1]

***

 The **applications of gesture controlled bot** are:                     
1. Gesture controlled face recognition  
2. Gesture controlled automatic door opening system                                               
3. Hand gesture controlled robot for military purpose
4. Gesture controlled mouse
5. Gesture based smart home
6. Gesture based drone
7. Gesture based car
8. 

***
## 1. Gesture Controlled Face Recognition
![](https://support.apple.com/library/content/dam/edam/applecare/images/en_US/iOS/ios12-iphone-x-face-id-hero.jpg)

Fig 1.1 Gesture Controlled Face Recognition [2]

|Sl.No.| __Electronic__ components used|Working principle identified|Links|remarks|
|------|---------------------------------------------------------------------------------|----|---|---|
|1|Time of flight sensor|This sensor detects motion and senses presence. Once this sensor picks up motion it kick starts the other sensors|https://www.eetimes.com/document.asp?doc_id=1332274&page_number=1 [3]||
|2| Dot projector|Projects infrared dots on the face to map depth and other features of the face in 3D |https://www.eetimes.com/document.asp?doc_id=1332274&page_number=1 [4]|A dot projector projects almost 30000 invisible dots on your face as an array of 173x173 dots.|
|3| Infrared camera|Picks up information from the dots of the dot projector|https://www.eetimes.com/document.asp?doc_id=1332274&page_number=2 [5]|It catches the reflections of the dots and sends the data with with the depth and feature of the face is calculated|
|4| Flood Illuminator|Helps to illuminate the picture being taken by the camera |https://www.eetimes.com/document.asp?doc_id=1332274&page_number=2 [6]|this thing is the reason that you can achieve brilliant blurred background in your photos|
|5| camera|Used to capture picture|https://www.eetimes.com/document.asp?doc_id=1332274&page_number=2 [7]|7 mega pixel f/2.2 1080p HD at 30 fps|
|6|processor|there are different processors for different companies. apple uses the A12 bionic processor's neural network that translates all the data recieved by the sensors into complex algorithms.|https://www.macworld.com/article/3225406/iphone-ipad/face-id-iphone-x-faq.html [8]|think of it this way. the processor makes your face the key and then creates a really complex math problem around that key|


The entire setup that is the collection of all of these sensors is called the "True Depth Camera system". From a security point of view it is much safer than fingerprint powered TouchID. it has an estimated failure rate of 1 in 1000000 attempts, whereas TouchID has a failure rate of 1 in 50000.All the face recognition data is stored locally on the device itself. when the device is locked all the data is wrapped up and the key is sent to the face recognition subsystem.When the faceID recognizes your face it gives the key to the device and your device is unlocked.

![](https://d3nevzfk7ii3be.cloudfront.net/igi/ExZnVQMHjuCGbHth.medium)

Fig 1.2 Gesture Controlled Face Recognition [9]

Apart from the obvious safety applications gesture based face recognition can be used for some fun activities as well like
##  Animoji

![](https://images.idgesg.net/images/article/2017/09/animoji-iphone-x-100735945-large.jpg) 

fig 1.3 Gesture Controlled Face Recognition [10]

##  Augmented Reality

![](https://i2.wp.com/anith.com/wp-content/uploads/2017/09/pokemon-go-developer-says-iphone-x-barely-scratches-the-surface-for-ar.png?fit=1200%2C630&ssl=1)

fig 1.4 Gesture Controlled Face Recognition [11]


***

## 2. Gesture controlled automatic door opening system

Probably the one of the most boring things in the world is to open doors. Especially if you are in a supermarket and you have bought 64 water melons(i don't know why) and are holding them in your hands(somehow); how do you open the door. Or you are rushing to the hospital and you are on a wheelchair, it's difficult. Automatically opening doors detect motion in front of them and open thus allowing the person to enter. These systems can employ various sensors like PIR Sensors or ultrasonic sensors or even pressure sensors. We have taken one such Arduino and PIR sensor based project.

![](https://www.gu-automatic.de/wAssets/img/produkte/schiebetueren/weblication/wThumbnails/hmfft_00-c25ddd30bc38fc9g79de649edb12baa4@min640.jpg)

Fig 2.1 Gesture controlled automatic door opening system [12]

### Hardware used: 

|sl no.|Electrical components|Mechanical components|Image|Working|Links|Remarks|
|-|-|-|-|-|-|-|
|1.|Arduino UNO|-|![](https://www.robotistan.com/arduino-uno-r3-clone-with-usb-cable-usb-chip-ch340-21282-27-B.jpg) Fig 2.2 [13]|This is a microcontroller that recieves the data from the PIR sensor and sends output signals accordingly to the motor driver|https://www.elprocus.com/automatic-door-opening-system-project-circuit/ [14]|The arduino can recieve sgnals in **Analog** or **Digital**. Analog means that it can take multiple values whereas digital has only two values **High** and **low**|
|2.|PIR Sensor|-|![](https://www.electronicshub.org/wp-content/uploads/2018/01/Arduino-PIR-Sensor-Tutorial-PIR-Sensor-1.jpg) Fig 2.3 [15]|There are two slots filled with IR sensitive material inside the PIR sensor. When there is no movement in front of the sensor both the slots recieve the same amount of radiations so the differential output is zero. When there is movement one of the slots receives more radiations than the other and thus the differential output is positive or negative as a result of which the door either opens or closes|https://www.electronicshub.org/automatic-door-opener-using-arduino/ [16]|PIR stands for Passive InfraRed which means that this sensor does not actually emit infrared radiations it just senses the radiations coming from other objects. Any object that is above -273 degrees Celsius(absolute zero) emits infrared rays. The PIR sensor can have a range of 7 metres and a viewing angle of 110 degrees. |
|3.|-|L298N Motor Driver Module|![](https://www.electronicshub.org/wp-content/uploads/2018/01/Arduino-DC-Motor-Control-using-L298N-Motor-Driver-Module.jpg) Fig 2.4 [17]|When the signal in the D out pin of the PIR sensor gives **HIGH** output the arduino sends the signal to the motor to open the door. the motor derives lot more power than is needed by the arduino board this can damage the board. So to save it from the same a motor shield is used which is also called a motor driver. |https://www.electronicshub.org/automatic-door-opener-using-arduino/ [18]|the arduino board works on a 5 V input whereas regular DC motors requires 6,12 or 24 volts.(depending on R.P.M)|

### Final Word

When the PIR Sensor detects any motion, its D out Pin will become HIGH. This pin is connected to the Arduino which will detect this HIGH Signal and understands that a person is approaching the door. Arduino then activates the L298N Motor Driver module to open the door. After some time the Arduino will once again activate the Motor Drive to close the door. The delay in the door closing can be programmed. And if a person is between the gates then the doors detect that and reopen.The estimated cost of building this prototype is around 2000 rupees.

***
##  3. Hand gesture controlled robot for military purpose

|Sl.No.|Electronic components used| Mechanical components used | Working principle | Links |
|------|----------|------|-------------------|-------|
| 1.| Arduino Nano | - |The data is captured by the Arduino, which then transmits a corresponding data to the Encoder, based on the orientation of the MPU6050 Sensor.| https://www.electronicshub.org/hand-gesture-controlled-robot/|
| 2. |MPU6050 Accelerometer/Gyroscope Sensor | -| Captures databased on the orientation of the MPU6050 Sensor.   | https://www.electronicshub.org/hand-gesture-controlled-robot/|
| 3.| HT-12E Encoder IC|-| Converts the 4-bit parallel data into serial data in order to transmit over RF link.|https://www.electronicshub.org/hand-gesture-controlled-robot/|
| 4.| HT-12D Decoder IC|-|Converts the serial data received by the RF Receiver into 4-bit parallel data. This parallel data can be used to drive the motors.|https://www.electronicshub.org/hand-gesture-controlled-robot/|
| 5.| 434 MHz RF Transmitter and Reciever|-| The transmitter part will continuously monitor the MPU6050 sensor.The RF Receiver receives the serial data and transmits it to the Decoder IC. |https://www.electronicshub.org/hand-gesture-controlled-robot/|
| 6.|-| DC Motors |Whenever a current carrying conductor is placed in a magnetic field, it experiences a mechanical force| https://www.electricaleasy.com/2014/01/basic-working-of-dc-motor.html |

![](https://www.electronicshub.org/wp-content/uploads/2015/12/Hand-Gesture-Controlled-Robot-Image-4.jpg)

 Fig [19] - **Transmitter Block Diagram** 


![](https://www.electronicshub.org/wp-content/uploads/2015/12/Hand-Gesture-Controlled-Robot-Image-5.jpg) 

Fig [20] - **Receiver Block Diagram**

***
## 4. Gesture controlled mouse

![](http://www.circuitstoday.com/wp-content/uploads/2017/11/Air-Mouse-Circuit-Using-Arduino-Accelerometer.jpg)

Fig 21 Prototype of gesture controlled mouse

|Sl.No|  _Electronic_ components used| _Mechanical_ Components used | Image | Specification | Working principle identified|Links|
|-----|---------------------------------------|----------------------------|-|----|---|---|
|1.|  Arduino | - | ![](http://www.circuitstoday.com/wp-content/uploads/2018/02/Arduino-Nano-Pinout-1024x544.jpg)Fig [22] | Nano and Leonardo| Arduino Nano recieves data from accelerometer and Arduino Leonardo transmits the data | http://www.circuitstoday.com/gesture-controlled-mouse-air-mouse-using-arduino-accelerometer    | 
|2.|RF Module|- | | ASK433 | Accelerometer sends the data through RF Communication and sends it to Arduino Nano. | https://www.electronicshub.org/hand-gesture-controlled-robot/ed. |                                
|3.| Resistor| - | | |Ohm's Law:the current through a conductor between two points is directly proportional to the voltage across the two points.|https://en.wikipedia.org/wiki/Ohm%27s_law |
|4.| - | Accelerometer  |  ![](https://www.elprocus.com/wp-content/uploads/2015/10/Accelerometer.jpg)Fig [23]   | MPU6050 |At any point in space according to equivalence principle there exist a local inertial frame and an accelerometer measures the acceleration relative to that frame|https://en.wikipedia.org/wiki/Accelerometer|
***




  
  


***
# 5. Gesture controlled drones.

# Introduction

They are UAVs (Unmanned Aerial Vehicles). However, they are more commonly known as drones.Drones are used in situations where manned flight is considered too risky or difficult. They provide troops with a 24-hour "eye in the sky", seven days a week. Each aircraft can stay aloft for up to 17 hours at a time, loitering over an area and sending back real-time imagery of activities on the ground[24].

![](http://techstartups.com/wp-content/uploads/2017/02/Handrone-on-TechStartups.com_.png)
fig 5.1 gesture controlled drone[25]

# Working principle:
An accelerometer will be fixed over on the hand that will detect the movement of the body, then it sends the signal to the microcontroller. That signal will be sent to the drone with the help of telemetry.[26]

| Sl.no | Electronic Component | Working principle | Link | Mechanical component | Working Principle | Links |
|-----|--------------------|-----------------|----|--------------------|-----------------|-----|
| 1 |ESC |An ESC can be a separate unit which lumps into the throttle receiver control channel or united into the receiver itself, as is the situation in most toy-grade R/C vehicles. Some R/C producers that connect exclusive hobbyist electronics in their entry-level vehicles, containers or aircraft use involved electronics that combine the two  on a sole circuit board. | https://www.elprocus.com/electronic-speed-control-esc-working-applications/ |propeller| The spinning of the quadcopter propeller blades push air down. All forces come in pairs (Newtons Third Law), which means for every action force there is an equal (in size) and opposite (in direction) reaction force. Therefore, as the rotor pushes down on the air, the air pushes up on the rotor|https://www.dronezon.com/learn-about-drones-quadcopters/how-a-quadcopter-works-with-propellers-and-motors-direction-design-explained|
|2|acclerometer|Some accelerometers use the piezoelectric effect - they contain microscopic crystal structures that get stressed by accelerative forces, which causes a voltage to be generated. Another way to do it is by sensing changes in capacitance. If you have two microstructures next to each other, they have a certain capacitance between them. If an accelerative force moves one of the structures, then the capacitance will change. Add some circuitry to convert from capacitance to voltage, and you will get an accelerometer. There are even more methods, including use of the piezoresistive effect, hot air bubbles, and light. Analog style accelerometers output a continuous voltage that is proportional to acceleration. E.g. 2.5V for 0g, 2.6V for 0.5g, 2.7V for 1g. Digital accelerometers usually use pulse width modulation (PWM) for their output. This means there will be a square wave of a certain frequency, and the amount of time the voltage is high will be proportional to the amount of acceleration.|https://www.dimensionengineering.com/info/accelerometers |servo motors|Servo motor works on PWM (Pulse width modulation) principle, means its angle of rotation is controlled by the duration of applied pulse to its Control PIN. Basically servo motor is made up of DC motor which is controlled by a variable resistor (potentiometer) and some gears. High speed force of DC motor is converted into torque by Gears. We know that WORK= FORCE X DISTANCE, in DC motor Force is less and distance (speed) is high and in Servo, force is High and distance is less. Potentiometer is connected to the output shaft of the Servo, to calculate the angle and stop the DC motor on required angle.|https://circuitdigest.com/article/servo-motor-basics|
|3|Gyroscope|When the gyroscope is applied with external torques or rotations about the given axis, the orientation can be measured by a precession phenomenon. When an object rotating about an axis is applied with external torque along a direction perpendicular to the rotational axis, the precession occurs.|https://www.azosensors.com/article.aspx?ArticleID=252|telemetry|telemetry works in the following way: Sensors at the source measure either electrical data (such as voltage or current) or physical data (such as temperature or pressure). These measurements are converted to specific electrical voltages. A multiplexer combines the voltages, along with timing data, into a single data stream for transmission to a remote receiver. Upon reception, the data stream is separated into its original components and the data is displayed and processed according to user specifications|https://whatis.techtarget.com/definition/telemetry|
|4|Magnetometer|The Hall Effect principle states that when a current carrying conductor is placed in a magnetic field, a voltage will be generated perpendicular to the direction of the field and the flow of current.|https://www.engineersgarage.com/articles/magnetometer|Barometer|Torricellian barometers. Photo: A Torricellian barometer (sometimes called a mercury barometer) is an inverted (upside-down) glass tube standing in a bath of mercury. Air pressure pushes down on the surface of the mercury, making some rise up the tube. The greater the air pressure, the higher the mercury rises.|https://www.explainthatstuff.com/barometers.html|
|6|Battery|The electrolyte is a chemical medium that allows the flow of electrical charge between the cathode and anode. When a device is connected to a battery — a light bulb or an electric circuit — chemical reactions occur on the electrodes that create a flow of electrical energy to the device|https://engineering.mit.edu/engage/ask-an-engineer/how-does-a-battery-work/ | Bluetooth|Bluetooth works by the simple principle of sending and receiving data in the form of radio waves. Every Bluetooth enabled device has a card-like attachment known as the Bluetooth adapter. It is this Bluetooth adapter that sends and receives data. A Bluetooth adapter has a particular range of connection. One electronic adaptor can notice another Bluetooth device only if the second device is present within the range of the first device. When they are within the range, they can strike up a connection between themselves. Striking up of connection between two Bluetooth devices are known as paring of devices.|https://www.indiastudychannel.com/resources/150970-How-Does-Bluetooth-Work-Working-Principle-In-Simple-Terms.aspx| 
|7|GPS|The working/operation of Global positioning system is based on the ‘trilateration’ mathematical principle. The position is determined from the distance measurements to satellites. From the figure, the four satellites are used to determine the position of the receiver on the earth. The target location is confirmed by the 4th satellite. And three satellites are used to trace the location place. A fourth satellite is used to confirm the target location of each of those space vehicles. Global positioning system consists of satellite, control station and monitor station and receiver. The GPS receiver takes the information from the satellite and uses the method of triangulation to determine a user’s exact position.|https://www.elprocus.com/how-gps-system-works/ |-|-|-|

# Applications:

An agricultural drone by Agridrones that can carry up to 25Kg. Certified by the Civil Aviation Authority of Israel.
An  drone is an unmanned aerial vehicle applied to farming in order to help increase crop production and monitor crop growth. Sensors and digital imaging capabilities can give farmers a richer picture of their fields. This information may prove useful in improving crop yields and farm efficiency.

Agricultural drones let farmers see their fields from the sky. This bird's-eye view can reveal many issues such as irrigation problems, soil variation, and pest and fungal infestations. Multispectral images show a near-infrared view as well as a visual spectrum view. The combination shows the farmer the differences between healthy and unhealthy plants, a difference not always clearly visible to the naked eye. Thus, these views can assist in assessing crop growth and production.they are extensively used in military systems and construction etc.[27]

# 6. Gesture  controlled car

In this application the car motion is regulated through gestures[28]. See more here https://youtu.be/rejZmqRrKMc [29]

![](https://i.ytimg.com/vi/rejZmqRrKMc/maxresdefault.jpg)

FIG 6.1 gesture controlled car[30]

|sl.no|electronic component|mechanical component|working principle|link|
|-----|--------------------|--------------------|-----------------|----| 
|1|arduino uno and genuino uno| - | This is a microcontroller that recieves the data from the PIR sensor and sends output signals accordingly to the motor driver| https://www.elprocus.com/automatic-door-opening-system-project-circuit/ |
|2|-|GY-521 MPU-6050 3 Axis Gyroscope+_Acclerometer module |There are many different ways to make an accelerometer! Some accelerometers use the piezoelectric effect - they contain microscopic crystal structures that get stressed by accelerative forces, which causes a voltage to be generated. Another way to do it is by sensing changes in capacitance. If you have two microstructures next to each other, they have a certain capacitance between them. If an accelerative force moves one of the structures, then the capacitance will change. Add some circuitry to convert from capacitance to voltage, and you will get an accelerometer. There are even more methods, including use of the piezoresistive effect, hot air bubbles, and light. When the gyroscope is applied with external torques or rotations about the given axis, the orientation can be measured by a precession phenomenon. When an object rotating about an axis is applied with external torque along a direction perpendicular to the rotational axis, the precession occurs.| https://www.google.com/search?q=gyroscope+working+principle&oq=gyrosc&aqs=chrome.1.69i59l2j69i57j69i61j0l2.9964j0j4&sourceid=chrome&ie=UTF-8|
|3|-|Texas instruments dual H-bridge motor drivers L293D|When the motor is directly connected to the o/p of the above ICs then, they might damaged. To overcome this problem, a motor control circuit is required, which can act as a bridge between the above motors and ICs (integrated circuits). | https://www.elprocus.com/h-bridge-motor-control-circuit-using-l293d-ic |
|4|3.7v LiPo battery and 9v battery|-|A battery works on the oxidation and reduction reaction of an electrolyte with metals. ... As a result of the oxidation reaction, one electrode gets negatively charged called cathode and due to the reduction reaction, another electrode gets positively charged called anode. |https://www.electrical4u.com/battery-working-principle-of-batteries/  |

# [7] Gesture controlled room lights:

![](https://user-images.githubusercontent.com/47135294/52226143-27f32480-28d2-11e9-87ca-4b531b0d2548.jpg)

|sl.no|mechanical component |electrical components| working principle|links|images|
|-----|-------------------|------------------|----------------------------------------|-------------|-----------------|
|1|-|Arduino UNO|This is a microcontroller that recieves the data from the PIR sensor and sends output signals accordingly to the motor driver|https://www.electronicshub.org/automatic-room-lights-using-arduino-pir-sensor/|![](https://user-images.githubusercontent.com/47135294/52224065-1b200200-28cd-11e9-9bbd-339eaa593097.png)|
|2|-|PIR sensor|PIR stands for Passive InfraRed which means that this sensor does not actually emit infrared radiations it just senses the radiations coming from other objects. Any object that is above -273 degrees Celsius(absolute zero) emits infrared rays. The PIR sensor can have a range of 7 metres and a viewing angle of 110 degrees|https://www.electronicshub.org/automatic-room-lights-using-arduino-pir-sensor/|![](https://user-images.githubusercontent.com/47135294/52224717-b36ab680-28ce-11e9-8143-ce9dbb3364f6.png)|
|3|-|Relay module|The relay is the device that open or closes the contacts to cause the operation of the other electric control. It detects the undesirable condition with an assigned area and gives the commands to the circuit breaker to disconnect the affected area through ON or OFF|https://www.electronicshub.org/automatic-room-lights-using-arduino-pir-sensor/|![](https://user-images.githubusercontent.com/47135294/52224830-02b0e700-28cf-11e9-956f-14ee3926a72d.png)|

## Working:
 Initially, when there is no human movement, the PIR Sensor doesn’t detect any person and its OUT pin stays LOW. As the person enters the room, the change in infrared radiation in the room is detected by the PIR Sensor.
As a result, the output of the PIR Sensor becomes HIGH. Since the Data OUT of the PIR Sensor is connected to Digital Pin 8 of Arduino, whenever it becomes HIGH, Arduino will activate the relay by making the relay pin LOW (as the relay module is an active LOW module).
This will turn the Light ON. The light stays turned ON as long as there is movement in front of the sensor.
If the person takes a nap or leaves the room, the IR Radiation will become stable (there will be no change) and hence, the Data OUT of the PIR Sensor will become LOW. This in turn will make the Arduino to turn OFF the relay (make the relay pin HIGH) and the room light will be turned OFF.

## Applications:
  A few applications of the Automatic Room Lights concept. Some of them are:  
Garage Lights
Bathroom Lights
Hand Dryers
Toilet Flushers
Security Lights



## 8. Gesture controlled robot arm:-

 |Sl.no|  _electronic_ componenets used|Mechanical componenets|Working principle|Link|Image|
 |------|-------------------------------------|---------------------------------|------------------------------|--------|------------------|
 |1|Myo gesture control armband|-|It measures electrical activity from your muscles to detect five gestures made by your hands and it transmits the information over a Bluetooth smart connection to communicate with compatible devices|https://www.hackster.io/joaquim_silveira/gestured-controlled-smart-home-871ddf|![](https://user-images.githubusercontent.com/47135294/52180624-ae463280-280e-11e9-98ce-3ccd236fd75e.png)
 |2|Arduino MKR1000|-|A piece of software or IDE that runs on your computer,used to write and upload computer code to the physical board|  https://www.hackster.io/joaquim_silveira/gestured-controlled-smart-home-871ddf|![](https://user-images.githubusercontent.com/47135294/52180712-beaadd00-280f-11e9-959b-7fbc60ebc386.jpg)
 |3|-|DC motor|Whenever an current carrying conductor is placed in a conductor,it experiences a mechanical force|    https://www.hackster.io/joaquim_silveira/gestured-controlled-smart-home-871ddf|![](https://user-images.githubusercontent.com/47135294/52180730-05003c00-2810-11e9-8663-257a36b57290.png)

  ![](https://user-images.githubusercontent.com/47135294/52181044-4ba36580-2813-11e9-8bad-3fecbbeaee46.gif)

## INTRODUCTION:
The term robot is coming from Czech word robota,which means,"forced labour".Most common manufacturing robot is the robotic Arm,which is a mechanical arm,usually programmable which perform the same function or similar to the human arm.The robotic arm usually made up of seven metal segment,joined by six joints.An industrial robot with six joints closely resembles a human arm and it is equivalent of a shoulder,an elbow,and a wrist.

## Types of robotic arm:-
The robotic arm can be characterized into 6 major categories based on mechanical structure.

## [1] Cartesian robot:
  It has three joints which coincide with standard X-Y-Z Cartesian axes.
![](https://user-images.githubusercontent.com/47135294/52213035-f3707000-28b3-11e9-9e5f-b41169008201.png)
## [2] Cylindrical robot:
  It has a number of joints that rotate on cylindrical axes,which rotate on one fixed rod.
![](https://user-images.githubusercontent.com/47135294/52213314-d4bea900-28b4-11e9-9cec-efd3ae13c5a9.png)
## [3] Spherical or polar arm:
 They are those with joints that allow it full rotation throughout a spherical range.
![](https://user-images.githubusercontent.com/47135294/52213647-ad1c1080-28b5-11e9-9a8f-31e0b3bd0adf.png)
## [4] SCARA robot:
 These robots have two parallel rotary joints to allow full movement throughout a plane,typically for pick and place work.
![](https://user-images.githubusercontent.com/47135294/52213860-49461780-28b6-11e9-8e4f-e345c662cd7d.png)
## [5] Articulated robots:
 Most commonly used configuration because of their flexibility in reaching any part of the working envelope.Mostly used in such complex application as welding,drilling and soldering operations.
![](https://user-images.githubusercontent.com/47135294/52214339-662f1a80-28b7-11e9-9bda-79e65fd97f07.jpg)
## Applications:
 Robotic arms are typically used for industrial applications.The application is the type of work robot is designed to do.
Different applications will have different requirements.Below are some of its applications:
* Welding robot
* Material handling robot
* Palletizing robot
* Painting robot
* Assembly robot














## References

[1] https://www.roboversity.com/resources/What-is-gesture-based-robots

[1.1] https://support.apple.com/library/content/dam/edam/applecare/images/en_US/iOS/ios12-iphone-x-face-id-hero.jpg

[3] https://www.eetimes.com/document.asp?doc_id=1332274&page_number=1

[4] https://www.eetimes.com/document.asp?doc_id=1332274&page_number=1

[5] https://www.eetimes.com/document.asp?doc_id=1332274&page_number=2

[6] https://www.eetimes.com/document.asp?doc_id=1332274&page_number=2

[7] https://www.eetimes.com/document.asp?doc_id=1332274&page_number=2

[8] https://www.macworld.com/article/3225406/iphone-ipad/face-id-iphone-x-faq.html

[9] https://d3nevzfk7ii3be.cloudfront.net/igi/ExZnVQMHjuCGbHth.medium

[10] https://images.idgesg.net/images/article/2017/09/animoji-iphone-x-100735945-large.jpg

[11] https://i2.wp.com/anith.com/wp-content/uploads/2017/09/pokemon-go-developer-says-iphone-x-barely-scratches-the-surface-for-ar.png?fit=1200%2C630&ssl=1

[12] https://www.gu-automatic.de/wAssets/img/produkte/schiebetueren/weblication/wThumbnails/hmfft_00-c25ddd30bc38fc9g79de649edb12baa4@min640.jpg

[13] https://www.robotistan.com/arduino-uno-r3-clone-with-usb-cable-usb-chip-ch340-21282-27-B.jpg

[14] https://www.elprocus.com/automatic-door-opening-system-project-circuit/

[15] https://www.electronicshub.org/wp-content/uploads/2018/01/Arduino-PIR-Sensor-Tutorial-PIR-Sensor-1.jpg

[16] https://www.electronicshub.org/automatic-door-opener-using-arduino/

[17] https://www.electronicshub.org/wp-content/uploads/2018/01/Arduino-DC-Motor-Control-using-L298N-Motor-Driver-Module.jpg

[18] https://www.electronicshub.org/automatic-door-opener-using-arduino/

[19]  https://www.electronicshub.org/hand-gesture-controlled-robot/

[20] https://www.electronicshub.org/hand-gesture-controlled-robot/ 

[21] http://www.circuitstoday.com/wp-content/uploads/2017/11/Air-Mouse-Circuit-Using-Arduino-Accelerometer.jpg

[22] http://www.circuitstoday.com/wp-content/uploads/2018/02/Arduino-Nano-Pinout-1024x544.jpg

[23]  https://www.elprocus.com/wp-content/uploads/2015/10/Accelerometer.jpg

[24]https://www.bbc.com/news/world-south-asia-10713898

[25]https://techstartups.com/2017/02/21/handrone-gesture-controlled-drone/

[26]https://www.skyfilabs.com/project-ideas/gesture-controlled-drone

[27]https://en.wikipedia.org/wiki/Agricultural_drone

[28]https://www.roboversity.com/resources/What-is-gesture-based-robots

[29]https://youtu.be/rejZmqRrKMc

[30]https://www.youtube.com/watch?v=rejZmqRrKMc

[19] https://www.hackster.io/joaquim_silveira/gestured-controlled-smart-home-871ddf

[20] https://www.electronicshub.org/automatic-room-lights-using-arduino-pir-sensor/

[21]  https://www.hackster.io/joaquim_silveira/gestured-controlled-smart-home-871ddf

[22] https://www.electronicshub.org/automatic-room-lights-using-arduino-pir-sensor/

*  https://www.eetimes.com/document.asp?doc_id=1332274&page_number=1 
* https://www.eetimes.com/document.asp?doc_id=1332274&page_number=2
* https://www.macworld.com/article/3225406/iphone-ipad/face-id-iphone-x-faq.html
* https://github.com/m-division-2018-2019/Team-11/blob/master/FaceID_Security_Guide.pdf

***

[2] **Gesture Controlled Automatic Door Opening System**

      1.) https://www.elprocus.com/automatic-door-opening-system-project-circuit/
      2.) https://www.electronicshub.org/automatic-door-opener-using-arduino/
      3.) https://www.electronicshub.org/automatic-door-opener-using-arduino/
 
***

[3] ### Hand Gesture Controlled Robot For Military Purpose




[4]

6.
[6.1]https://www.bbc.com/news/world-south-asia-10713898

[6.3]https://www.skyfilabs.com/project-ideas/gesture-controlled-drone

[6.4]https://en.wikipedia.org/wiki/Agricultural_drone

[7.1] https://youtu.be/rejZmqRrKMc
https://www.roboversity.com/resources/What-is-gesture-based-robots

[2] https://create.arduino.cc/projecthub/projects/tags/gesture

[3] https://support.apple.com/en-jo/HT208109

 
[3.1] https://www.electronicshub.org/hand-gesture-controlled-robot/

[3.2] https://www.electronicshub.org/hand-gesture-controlled-robot/ 

[4.1] http://www.circuitstoday.com/wp-content/uploads/2017/11/Air-Mouse-Circuit-Using-Arduino-Accelerometer.jpg

[4.2] http://www.circuitstoday.com/wp-content/uploads/2018/02/Arduino-Nano-Pinout-1024x544.jpg

[4.3] https://www.elprocus.com/wp-content/uploads/2015/10/Accelerometer.jpg

 
[] https://www.google.com/search?q=images+of+gesture+controlled+robot&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjvk9HM_pXgAhWIPY8KHZpYAgMQ_AUIDigB&biw=1396&bih=686#imgrc=gxj1yLDlk59UqM:


[7]

***
