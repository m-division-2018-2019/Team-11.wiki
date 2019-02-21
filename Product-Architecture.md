# Glass Box

![](https://github.com/m-division-2018-2019/Team-11/blob/master/Screenshot%20(12).png)


# Subsystems

![](https://github.com/m-division-2018-2019/Team-11/blob/master/units.png)

# Component Hierarchy

![](https://github.com/m-division-2018-2019/Team-11/blob/master/Screenshot%20(2).png)

# Interaction details:

## Sub system 1:
|interactions|sub system 2|sub system 3|sub system 4|
|------------|------------|------------|------------|
|energy interaction|0|0|0|
|data interaction|1|1|1|
|material interaction|0|0|0|
|spatial interaction|0|0|0|

Explanation:

Data: The commands is given from the communication unit to movement, damage and defence units.

## Sub system 2:
|interactions|sub system 1|sub system 3|sub system 4|
|------------|------------|------------|------------|
|energy interaction|0|1|1|
|data interaction|1|0|0|
|material interaction|0|0|0|
|spatial interaction|0|1|1|

Explanation:

energy: The power from the movement unit is supplied to the attack and defence units

data: the command to actuate the movement of the wheels comes from the communication unit

spatial: The hammer and the fork is physically connected with the movement unit

## Sub system 3:
|interactions|sub system 1|sub system 2|sub system 4|
|------------|------------|------------|------------|
|energy interaction|0|1|0|
|data interaction|1|0|0|
|material interaction|0|0|0|
|spatial interaction|0|1|0|

Explanation:
energy: The power from the movement unit is supplied to move the hammer

data: the command to move the hammer comes from the communication unit

spatial: the hammer is physically connected to the movement unit 

## Sub system 4:
|interactions|sub system 1|sub system 2|sub system 3|
|------------|------------|------------|------------|
|energy interaction|0|1|0|
|data interaction|1|0|0|
|material interaction|0|0|0|
|spatial interaction|0|1|0|

Explanation:

energy: The power from the movement unit is supplied to move the fork

data: the command to move the fork comes from the communication unit

spatial: the fork is physically connected to the movement unit 
