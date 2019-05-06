## SUB SYSTEM 1: CHASSIS AND CONTROL UNIT:

## Building System Photo:
### Chassis

![ll](https://user-images.githubusercontent.com/46916540/56473999-caae4e80-6490-11e9-8fc5-752d97d2097d.jpg)

### Control unit

![nn](https://user-images.githubusercontent.com/46916540/56480545-3536ad00-64d8-11e9-964e-4876087ba2de.jpg)

### Fabrication plan:

Sl. No.|off the shelf part/custom made/hand crafted part|type of material|fabrication process needed
-|-|-|-
1.|Box|Acrylic sheet 4mm|Laser cutting
2.|clamp|1"steel L clamp|cutting and drilling
3.|arduino controller|semiconductor|-
4.|resistor|metal|-
5.|IC|semiconductor|-
6.|speaker|metal and plastic|-
7.|transistor|semiconductor|-
8.|jumper cables|metal|-

### Interaction Plan Aspect details:

Sub system 1:

-|sub system 2|sub system 3
-|-|-
**Energy interaction**|1|0
**Data interaction**|1|0
**Material interaction**|0|0
**Spatial interaction**|0|0

### Explanation:

Between Transmission and entertaining unit and Sliding unit: there is energy and data interaction between these two units.

Between Transmission and entertaining unit and Door and arm unit: No interaction between these two units.


### Program:(For Audio)

````````void setup() {
   pinMode(3,OUTPUT);// put your setup code here, to run once:

}

void loop() {
 /* for(int i=0;i<50;i++)
       {
         digitalWrite(3,HIGH);
         delayMicroseconds(45);
         digitalWrite(3,LOW);
         delayMicroseconds(1000);
       }
       for(int i=0;i<100;i++)
       {
         digitalWrite(3,HIGH);
         delayMicroseconds(55);
         digitalWrite(3,LOW);
         delayMicroseconds(500);
       }  
        */
  for(int i=0;i<500;i++)
       {
         digitalWrite(3,HIGH);
         delayMicroseconds(800);
         digitalWrite(3,LOW);
         delayMicroseconds(50);
       }
       for(int i=0;i<900;i++)
       {
         digitalWrite(3,HIGH);
         delayMicroseconds(500);
         digitalWrite(3,LOW);
         delayMicroseconds(50);
       }  
             
  for(int i=0;i<500;i++)
       {
         digitalWrite(3,HIGH);
         delayMicroseconds(300);
         digitalWrite(3,LOW);
         delayMicroseconds(50);
       }``
       for(int i=0;i<900;i++)
       {
         digitalWrite(3,HIGH);
         delayMicroseconds(100);
         digitalWrite(3,LOW);
         delayMicroseconds(50);
       }  


````````


### Fuctionality Test:

Planned Inputs for the function|Test Procedure|Expected Outputs|Actual Outputs after testing|Pass/Fail
-|-|-|-|-
Voltage supply and code|uploading the code by providing voltage supply|when switch is on ,audio gets on|audio gets on when switch gets on|PASS