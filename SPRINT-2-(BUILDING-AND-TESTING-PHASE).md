## SUB SYSTEM 2: SLIDING UNIT:

### Sub system Photo:
![jj](https://user-images.githubusercontent.com/46916540/56480493-f4d72f00-64d7-11e9-84d5-9ab9d53079bd.jpg)

### Fabrication Plan:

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


### Interaction Aspect Details:

 Sub system 2:

-|sub system 1|sub system 3
-|-|-
**Energy interaction**|1|1
**Data interaction**|1|1
**Material interaction**|0|0
**Spatial interaction**|0|0

###  Explanation:

Between Sliding unit and Transmission and entertaining unit: There is energy and data interaction between these two units.

Between Sliding unit and Door and arm unit: There is energy and data interaction between these two units.


### Program:

````
`const int steppin=10;
const int dirpin=11;
void setup() {
  pinMode(steppin,OUTPUT);//step
  pinMode(dirpin,OUTPUT);//dir
  // put your setup code here, to run once:

}

void loop() {
   digitalWrite(dirpin,HIGH);    //step forward
    for(int x=0;x<400;x++)
    {
      digitalWrite(steppin,HIGH);
      delayMicroseconds(400);
      digitalWrite(steppin,LOW);
      delayMicroseconds(800);
    }
    delay(100);
    
   
    
    digitalWrite(dirpin,LOW);    //step backward
    for(int x=0;x<400;x++)
    {
      digitalWrite(steppin,HIGH);
      delayMicroseconds(400);
      digitalWrite(steppin,LOW);
      delayMicroseconds(800);
    }
    
    delay(100);
  // put your main code here, to run repeatedly:

}`

````

### Fuctionality Test:

Functions|Planned Inputs|Test Procedure|Expected Outputs|Actual Outputs after testing|Pass/Fail
-|-|-|-|-|-