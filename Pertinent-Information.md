  #  Gesture controlled bot
 ## Introduction
 A _gesture controlled robot_ is a kind of robot which functions depending upon the signals given through hand gestures.Here one only needs to move  hand to _control_ robot._Interacting_ with the devices in 3Dspace is a special,almost a surreal kind of feeling and applications for gesture based input are limitless.    
Gesture based robots can use different technologies viz. _Accelerometer based sensing_ (wired and wireless) or _image_ _processing._[1]
***

 The **applications of gesture controlled bot** are:                     
*  FaceID                                                         
*  Hand gesture controlled robot for military purpose
*  Gesture controlled car
*  Gesture based home automation system
*  Arduino game controller 
*  Gesture controlled toy [2] 

***
## FaceID
![](https://www.etradesupply.com/blog/wp-content/uploads/2017/12/iphonex-frontsensors.jpg)

Fig [3]

|Sl.No.| __Electronic__ components used|Working principle identified|Links|
|------|---------------------------------------------------------------------------------|----|-----|
|1|Time of flight sensor|This sensor detects motion and senses presence. Once this sensor picks up motion it kick starts the other sensors|https://www.eetimes.com/document.asp?doc_id=1332274&page_number=1|
|2| Dot projector|Projects infrared dots on the face to map depth and other features of the face in 3D|https://www.eetimes.com/document.asp?doc_id=1332274&page_number=1|
|3| Infrared camera|Picks up information from the dots of the dot projector|https://www.eetimes.com/document.asp?doc_id=1332274&page_number=2|
|4| Flood Illuminator|Helps identifying the face in low light conditions by altering exposure of the front camera|https://www.eetimes.com/document.asp?doc_id=1332274&page_number=2|
|5| Front camera|Used to capture picture of the user|https://www.eetimes.com/document.asp?doc_id=1332274&page_number=2|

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

 Fig [4] - **Transmitter Block Diagram** 


![](https://www.electronicshub.org/wp-content/uploads/2015/12/Hand-Gesture-Controlled-Robot-Image-5.jpg) 

Fig [5] - **Receiver Block Diagram**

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
### Some images of _Gesture controlled bot_

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSs7vbabedd_a1OmfX4DBMW0qVkxgQ40zHY0JpVHr8_8bMDQtlJdA)
Fig  [6]
![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcRUYJzgFtykLW-unXB78nwjGnrCsdw7WMKzEgE0v3qzD3wBtgma)
Fig  [7]
***
## Gesture controlled smart home
![](https://user-images.githubusercontent.com/47135294/52074202-5d84ce80-25af-11e9-82ea-ffb558304c48.jpg)

Fig  [8]

 |Sl.no|  _electronic_ componenets used|Mechanical componenets|Working principle|Link|
 |------|-------------------------------------|---------------------------------|------------------------------|--------|
 |1|Myo gesture control armband|-|It measures electrical activity from your muscles to detect five gestures made by your hands and it transmits the information over a Bluetooth smart connection to communicate with compatible devices|![](https://user-images.githubusercontent.com/47135294/52078252-befd6b00-25b8-11e9-8756-760c5249f4c3.png)|
|2|Arduino MKR1000|-|A piece of software or IDE that runs on your computer,used to write and upload computer code to the physical board|![](https://user-images.githubusercontent.com/47135294/52077391-ebb08300-25b6-11e9-839c-bc2f8870d8e5.jpg)|
 |3|-|DC motor|Whenever an current carrying conductor is placed in a conductor,it experiences a mechanical force|![](https://user-images.githubusercontent.com/47135294/52077845-f6b7e300-25b7-11e9-965e-77edabf7d30e.png)|

# References

[1] https://www.roboversity.com/resources/What-is-gesture-based-robots

[2] https://create.arduino.cc/projecthub/projects/tags/gesture

[3]

 
[4] https://www.electronicshub.org/hand-gesture-controlled-robot/


[5] https://www.electronicshub.org/hand-gesture-controlled-robot/ 


[6] https://www.google.com/search?q=images+of+gesture+controlled+robot&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjvk9HM_pXgAhWIPY8KHZpYAgMQ_AUIDigB&biw=1396&bih=686#imgrc=gxj1yLDlk59UqM:


[7]https://www.google.com/searchq=images+of+gesture+controlled+robot&source=lnms&tbm=isch&sa=X&ved=0ahUKEwjvk9HM_pXgAhWIPY8KHZpYAgMQ_AUIDigB&biw=1396&bih=686#imgrc=KyfzzgTnjW9QYM:

***
