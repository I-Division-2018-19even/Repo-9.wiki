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
Total|-|4|DATUM|7|6

### The Best Concept selected is: DESIGN IDEA 4 

![best design](https://user-images.githubusercontent.com/46934871/52944438-650ceb80-3395-11e9-8a38-c4f4fc7551ae.jpg)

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
1|Transmitting unit
2|Entertaining unit
3|sliding unit
4|Door and arm unit

## Functional Tree v/s Component Hierarchy 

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

-|sub system 2|sub system 3|sub system 4
-|-|-|-
**Energy interaction**|1|1|1
**Data interaction**|1|1|1
**Material interaction**|0|0|0
**Spatial interaction**|0|0|0

### Explanation:

Between Transmitting unit and Entertaining unit:  Transmission of electrical energy and data from Transmitting unit to Entertaining unit.

Between Transmitting unit and sliding unit:  Transmission of electrical energy and data from Transmitting unit to sliding unit.

Between Transmitting unit and Door and arm unit: Transmission of electrical energy and data from Transmitting unit to Door and arm unit


## Sub system 2:

-|sub system 1|sub system 3|sub system 4
-|-|-|-
**Energy interaction**|1|0|0
**Data interaction**|1|0|0
**Material interaction**|0|0|0
**Spatial interaction**|0|0|0

###  Explanation:

Between Entertaining unit and Transmitting unit: There is energy and data interaction between the units.

Between Entertaining unit and sliding unit: No interaction between the units.

Between Entertaining unit and Door and arm unit: No interaction between the units.

## Sub system 3:

-|sub system 1|sub system 2|sub system 4
-|-|-|-
**Energy interaction**|1|0|0
**Data interaction**|1|0|1
**Material interaction**|0|0|0
**Spatial interaction**|0|0|1

### Explanation: 

Between sliding unit and Entertaining unit: There is energy and data interaction between the units.

Between sliding unit and Transmitting unit: No interaction between the units.

Between sliding unit and Door and arm unit: Data interaction from slider to arm to off switch is possible and between sliding and arm movement i,e., spatial interaction is possible. 


## Sub system 4:

-|sub system 1|sub system 2|sub system 3
-|-|-|-
**Energy interaction**|1|0|0
**Data interaction**|1|0|1
**Material interaction**|0|0|0
**Spatial interaction**|0|0|1

### Explanation:
Between door and arm unit and Transmiting unit: There is energy and data interaction between the units.

Between door and arm unit and entertaining unit: No interaction between the units.

Between Door and arm unit and Sliding unit: Data interaction and spatial interaction between slider and arm is possible. 
