![](https://www.google.com/imgresimgurl=https%3A%2F%2Fwww.menkind.co.uk%2Fmedia%2Fcatalog%2Fproduct%2Fcache%2F4bfa87906ad51e03f514746895e87cfe%2Fm%2Fo%2Fmotion-drone1b-1000x1000.jpg&imgrefurl=https%3A%2F%2Fwww.menkind.co.uk%2Fmotion-control-drone&docid=m2mzaTmJ51P32M&tbnid=bHlUuQ1IE6wnJM%3A&vet=10ahUKEwiSmdee-p7gAhUPWX0KHR90AUwQMwhAKAAwAA..i&w=550&h=550&bih=577&biw=1366&q=gesture%20controlled%20drone%20uses&ved=0ahUKEwiSmdee-p7gAhUPWX0KHR90AUwQMwhAKAAwAA&iact=mrc&uact=8) 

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

 Fig [3.1] - **Transmitter Block Diagram** 


![](https://www.electronicshub.org/wp-content/uploads/2015/12/Hand-Gesture-Controlled-Robot-Image-5.jpg) 

Fig [3.2] - **Receiver Block Diagram**

***
## 4. Gesture controlled mouse

![](http://www.circuitstoday.com/wp-content/uploads/2017/11/Air-Mouse-Circuit-Using-Arduino-Accelerometer.jpg)

Fig 4.1 Prototype of gesture controlled mouse

|Sl.No|  _Electronic_ components used| _Mechanical_ Components used | Image | Specification | Working principle identified|Links|
|-----|---------------------------------------|----------------------------|-|----|---|---|
|1.|  Arduino | - | ![](http://www.circuitstoday.com/wp-content/uploads/2018/02/Arduino-Nano-Pinout-1024x544.jpg)Fig [4.2] | Nano and Leonardo| Arduino Nano recieves data from accelerometer and Arduino Leonardo transmits the data | http://www.circuitstoday.com/gesture-controlled-mouse-air-mouse-using-arduino-accelerometer    | 
|2.|RF Module|- | | ASK433 | Accelerometer sends the data through RF Communication and sends it to Arduino Nano. | https://www.electronicshub.org/hand-gesture-controlled-robot/ed. |                                
|3.| Resistor| - | | |Ohm's Law:the current through a conductor between two points is directly proportional to the voltage across the two points.|https://en.wikipedia.org/wiki/Ohm%27s_law |
|4.| - | Accelerometer  |  ![](https://www.elprocus.com/wp-content/uploads/2015/10/Accelerometer.jpg)Fig [4.3]   | MPU6050 |At any point in space according to equivalence principle there exist a local inertial frame and an accelerometer measures the acceleration relative to that frame|https://en.wikipedia.org/wiki/Accelerometer|
***

## 5. Gesture controlled smart home

![](https://user-images.githubusercontent.com/47135294/52074202-5d84ce80-25af-11e9-82ea-ffb558304c48.jpg)

Fig  [8]

 |Sl.no|  _electronic_ componenets used|Mechanical componenets|Working principle|Link|Image|
 |------|-------------------------------------|---------------------------------|------------------------------|--------|------------------|
 |1|Myo gesture control armband|-|It measures electrical activity from your muscles to detect five gestures made by your hands and it transmits the information over a Bluetooth smart connection to communicate with compatible devices|https://www.hackster.io/joaquim_silveira/gestured-controlled-smart-home-871ddf|![](https://user-images.githubusercontent.com/47135294/52180624-ae463280-280e-11e9-98ce-3ccd236fd75e.png)
 |2|Arduino MKR1000|-|A piece of software or IDE that runs on your computer,used to write and upload computer code to the physical board|  https://www.hackster.io/joaquim_silveira/gestured-controlled-smart-home-871ddf|![](https://user-images.githubusercontent.com/47135294/52180712-beaadd00-280f-11e9-959b-7fbc60ebc386.jpg)
 |3|-|DC motor|Whenever an current carrying conductor is placed in a conductor,it experiences a mechanical force|    https://www.hackster.io/joaquim_silveira/gestured-controlled-smart-home-871ddf|![](https://user-images.githubusercontent.com/47135294/52180730-05003c00-2810-11e9-8663-257a36b57290.png)

  ![](https://user-images.githubusercontent.com/47135294/52181044-4ba36580-2813-11e9-8bad-3fecbbeaee46.gif)

## INTRODUCTION:


  
  


***
# 6. Gesture controlled drones.

# Introduction

They are UAVs (Unmanned Aerial Vehicles). However, they are more commonly known as drones.Drones are used in situations where manned flight is considered too risky or difficult. They provide troops with a 24-hour "eye in the sky", seven days a week. Each aircraft can stay aloft for up to 17 hours at a time, loitering over an area and sending back real-time imagery of activities on the ground[6.1].

![](http://techstartups.com/wp-content/uploads/2017/02/Handrone-on-TechStartups.com_.png)



# Working principle:
An accelerometer will be fixed over on the hand that will detect the movement of the body, then it sends the signal to the microcontroller. That signal will be sent to the drone with the help of telemetry.[6.3]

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

Agricultural drones let farmers see their fields from the sky. This bird's-eye view can reveal many issues such as irrigation problems, soil variation, and pest and fungal infestations. Multispectral images show a near-infrared view as well as a visual spectrum view. The combination shows the farmer the differences between healthy and unhealthy plants, a difference not always clearly visible to the naked eye. Thus, these views can assist in assessing crop growth and production[6.4]they are extensively used in military systems and construction etc.

# 7. Gesture  controlled car

In this application the car motion is regulated through gestures.
 ![](data:image/jpeg;base64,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)
|sl.no|electronic component|mechanical component|working principle|link|
|-----|--------------------|--------------------|-----------------|----| 
|1|arduino uno and genuino uno|-|This is a microcontroller that recieves the data from the PIR sensor and sends output signals accordingly to the motor driver|https://www.elprocus.com/automatic-door-opening-system-project-circuit/ |
|2|-|GY-521 MPU-6050 3 Axis Gyroscope+_Acclerometer module |There are many different ways to make an accelerometer! Some accelerometers use the piezoelectric effect - they contain microscopic crystal structures that get stressed by accelerative forces, which causes a voltage to be generated. Another way to do it is by sensing changes in capacitance. If you have two microstructures next to each other, they have a certain capacitance between them. If an accelerative force moves one of the structures, then the capacitance will change. Add some circuitry to convert from capacitance to voltage, and you will get an accelerometer. There are even more methods, including use of the piezoresistive effect, hot air bubbles, and light. When the gyroscope is applied with external torques or rotations about the given axis, the orientation can be measured by a precession phenomenon. When an object rotating about an axis is applied with external torque along a direction perpendicular to the rotational axis, the precession occurs.| https://www.google.com/search?q=gyroscope+working+principle&oq=gyrosc&aqs=chrome.1.69i59l2j69i57j69i61j0l2.9964j0j4&sourceid=chrome&ie=UTF-8|
|3|-|Texas instruments dual H-bridge motor drivers L293D|When the motor is directly connected to the o/p of the above ICs then, they might damaged. To overcome this problem, a motor control circuit is required, which can act as a bridge between the above motors and ICs (integrated circuits). |https://www.elprocus.com/h-bridge-motor-control-circuit-using-l293d-ic/ |
|4|3.7v LiPo battery and 9v battery|-|A battery works on the oxidation and reduction reaction of an electrolyte with metals. ... As a result of the oxidation reaction, one electrode gets negatively charged called cathode and due to the reduction reaction, another electrode gets positively charged called anode.|https://www.electrical4u.com/battery-working-principle-of-batteries/ |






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

[19]

[20]

[21]

[22]

[23]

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
