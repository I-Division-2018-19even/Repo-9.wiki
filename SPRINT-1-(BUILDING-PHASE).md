## SUB SYSTEM 1: CHASSIS AND CONTROL UNIT:

## Building System Photo:
### Chassis

![ll](https://user-images.githubusercontent.com/46916540/56473999-caae4e80-6490-11e9-8fc5-752d97d2097d.jpg)

### Control unit

![nn](https://user-images.githubusercontent.com/46916540/56480545-3536ad00-64d8-11e9-964e-4876087ba2de.jpg)

### Fabrication plan:

### Interaction Plan Aspect details:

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