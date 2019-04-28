## SUB SYSTEM NAME: DOOR AND ARM UNIT

### Sub system photo:

### Fabrication plan:

### Interaction aspect details:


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