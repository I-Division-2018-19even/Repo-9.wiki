## SUB SYSTEM NAME: DOOR AND ARM UNIT

### Sub system photo:

![arm](https://user-images.githubusercontent.com/46929424/57204866-1ce68800-6fd8-11e9-983f-c0eeaa2541b7.jpeg)

### Fabrication plan:

part|off the shelf/custom made/hand crafted part|type of material|fabrication process needed
-|-|-|-
1.|servo motor|MG995|-
2.|arm|nylon rod/foam sheet|cutting and drilling
3.|L clamp|1" L clamp|cutting
4.|base|plywood|cutting
5.|hinge|metal|-
### Interaction aspect details:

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





### Program:

```
#include <Servo.h>
Servo myservo;  
void setup() {
 myservo.attach(9);  
}
void loop() {
                                   
    myservo.write(180);              
    delay(10); 
    myservo.write(-180);              
    delay(10);                      
 
                       
}
```

### Fuctionality Test:

Planned Inputs for Functions|Test Procedure|Expected Outputs|Actual Outputs after testing|Pass/Fail
-|-|-|-|-
uploading the code|ON the switch,robotic arm will off the switch|switch should off by robotic arm|robotic arm off the switch according to the position of switch|PASS