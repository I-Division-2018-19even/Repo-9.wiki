## Weights assigned to prioritized objectives:

1. Entertainment
2. Interactive
3. Safety
4. Light weight


## Assign weightage for stated objectives

Objectives|Weightage
-|-
Entertainment|8
Interactive|7
Safety|4
Light weight|3


## PUGH CHART:

Objectives|weightage|Design idea 1|Design idea 2|Design idea 3|Design idea 4
-|-|-|-|-|-
Entertainment|8|0|DATUM|0|+
Interactive|7|0|DATUM|0|0
Safety|4|+|DATUM|+|-
Light weight|3|0|DATUM|+|+
Score(+)|-|4|DATUM|7|11
Score(-)|-|0|DATUM|0|4
Total|-|4|DATUM|7|7

### The Best Concept selected is: DESIGN IDEA 3 and DESIGN IDEA 4

## Justifications:

Design idea no.|Objective|score given|Justification
-|-|-|-
1|Entertainment|0|Because the entertaining unit is same as that of DATUM
-|Interactive|0|Interaction with the user is same as that of DATUM
-|Safety||
-|Light weight||
2|Entertainment||
-|Interactive||
-|Safety||
-|Light weight||
3|Entertainment|0|Because the entertaining unit is same as that of DATUM
-|Interactive|0|Interaction with the user is same as that of DATUM
-|Safety||
-|Light weight||
4|Entertainment|0|Because the entertaining unit is same as that of DATUM
-|Interactive|+|Visible sliding switch 
-|Safety||
-|Light weight||









## Clustering of sub function and function int to sub system in Glass box


## Identified subsystems list
sl no| Sub system name
-|-
1|Transmitting unit
2|Entertaining unit
3|sliding unit
4|Door and arm unit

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
