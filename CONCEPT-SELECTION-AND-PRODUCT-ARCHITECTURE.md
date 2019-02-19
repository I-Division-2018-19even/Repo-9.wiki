## Weights assigned to prioritized objectives:

1. Entertainment
2. Interactive
3. Safety
4. Light weight


## Assign weightage for stated objectives

Objectives|Weightage
-|-
Entertainment|9
Interactive|7
Safety|4
Light weight|3


## PUGH CHART:

Objectives|weightage|Design idea 1|Design idea 2|Design idea 3|Design idea 4
-|-|-|-|-|-
Entertainment|9|0|DATUM|0|+
Interactive|7|0|DATUM|0|0
Safety|4|+|DATUM|+|-
Light weight|3|0|DATUM|+|+
Score(+)|-|4|DATUM|7|12
Score(-)|-|0|DATUM|0|4
Total|-|4|DATUM|7|8

### The Best Concept selected is: DESIGN IDEA 4 
![D4](https://user-images.githubusercontent.com/46934871/52945930-e0bc6780-3398-11e9-9fcf-ee75fcbddae0.jpg)

## Justifications:

Design idea no.|Objective|score given|Justification
-|-|-|-
1|Entertainment|0|Because the entertaining unit is same as that of DATUM
-|Interactive|0|Interaction with the user is same as that of DATUM
-|Safety|+|slider crank mechanism of sliding is more safer than rack and pinion
-|Light weight|0|approx. both the machines weighs same
2|Entertainment||DATUM
-|Interactive||DATUM
-|Safety||DATUM
-|Light weight||DATUM
3|Entertainment|0|Because the entertaining unit is same as that of DATUM
-|Interactive|0|Interaction with the user is same as that of DATUM
-|Safety|+|belt drive plays safer sliding than rack and pinion
-|Light weight|+|small pulleys with timer belt and slider on light bars have less weight
4|Entertainment|+|Visible sliding switch is more entertaining than DATUM
-|Interactive|0|Interaction with the user is same as that of DATUM
-|Safety|-|as sliding switches are on the box, it is less safer
-|Light weight|+|belt drive is used to slide switch and fixed arm,so it is light weight









## Clustering of sub function and function int to sub system in Glass box

![subsystem](https://user-images.githubusercontent.com/46948818/52941884-d184ec00-338f-11e9-9975-5acac1c1b366.png)


## Identified subsystems list
sl no| Sub system name
-|-
1|Transmission and entertaining unit
2|Sliding unit
3|Door and arm unit


## Functional Tree v/s Component Hierarchy

 ![g](ch.bmp)

Functions|Components
-|-
Electrical Energy|Battery,Electrical Supply
Sense|Ir Sensor
Audio|SD card module, mini speaker, micro SD card, robotic voice
Moody Picture Lift|Simple arm
Sliding|Belt drive
Positioning|IR Sensor
Door|Tool box
Arm|Jointed arm

## Sub system 1:

-|sub system 2|sub system 3
-|-|-
**Energy interaction**|1|0
**Data interaction**|1|0
**Material interaction**|0|0
**Spatial interaction**|0|0

### Explanation:

Between Transmission and entertaining unit and Sliding unit: there is energy and data interaction between these two units.

Between Transmission and entertaining unit and Door and arm unit: No interaction between these two units.


## Sub system 2:

-|sub system 1|sub system 3
-|-|-
**Energy interaction**|1|1
**Data interaction**|1|1
**Material interaction**|0|0
**Spatial interaction**|0|0

###  Explanation:

Between Sliding unit and Transmission and entertaining unit: There is energy and data interaction between these two units.

Between Sliding unit and Door and arm unit: There is energy and data interaction between these two units.


## Sub system 3:

-|sub system 1|sub system 2
-|-|-
**Energy interaction**|0|1
**Data interaction**|0|1
**Material interaction**|0|0
**Spatial interaction**|0|0

### Explanation: 

Between Door and arm unit and Transmission and entertaining unit: No interaction between these two units.

Between Door and arm unit and sliding unit:  There is energy and data interaction between these two units.


