## SUB SYSTEM NAME: DOOR AND ARM UNIT

### Sub system photo:

### Fabrication plan:

### Interaction aspect details:


### Program:

```
#include <Servo.h>
Servo myservo;  // create servo object to control a servo
              // a maximum of eight servo objects can be created
    // variable to store the servo position
void setup() {
 myservo.attach(9);  // attaches the servo on pin 9 to the servo object
}
void loop() {
                                   // in steps of 1 degree
    myservo.write(180);              // tell servo to go to position in variable 'pos'
    delay(10); 
    myservo.write(-180);              // tell servo to go to position in variable 'pos'
    delay(10);                       // waits 15ms for the servo to reach the position
 // waits 15ms for the servo to reach the position
 
                        // waits 15ms for the servo to reach the position
 }
```