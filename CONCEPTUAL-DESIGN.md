## BLACK BOX REPRESENTATION


![BLACK BOX](https://user-images.githubusercontent.com/46934871/52634931-7f0a8200-2eee-11e9-8d55-15219509648e.png)

## MAIN FUNCTIONS OF SYSTEM

1. User authentication.
2. Interaction of system. 
3. Sliding.
4. Movement of robotic arm.
5. Opening the door.
6. User turns it on and it turns off by itself.
7. Every flip of the switch will also make comic reaction for entertaining.
8. Flip of the switch will also play audio.

## USER INTERACTION-SYSTEM BEHAVIOR TABLE


User interaction|System behavior
-|-
Turn on switch|sense the switch
-|-
              |Identify switch 
-|-
              |Read and send signal
-|-
              |Open door
-|-
              |Slide arm
-|-
              |Move arm
-|-
              |Arm off the switch,lift the picture
-|-
              |Read signal
-|- 
              |Play audio
-|-
Again turn on switch|system repeats the same behavior.

## FUCTIONAL TREE

![FUCTIONAL TREE](https://user-images.githubusercontent.com/46934871/52681012-72267680-2f60-11e9-8aa3-02bc71fcdbc0.jpeg)


## GLASS BOX REPRESENTATION


![Glass Box](https://user-images.githubusercontent.com/46934871/52649748-e3d5d480-2f0e-11e9-9305-f01d9e16889c.jpeg)

## MORPHOLOGICAL CHART

Sl.NO|FUNCTION|MEAN 1|MEAN 2|MEAN 3|MEAN 4
-|-|-|-|-|-
1|Switch|Single pole single throw|Single pole double throw| Double pole single throw
2|Sense|Capacitive  or resistive touch sensor|Digital|Analog|Radar sensor
3|Identify switch|Biometric sensor|Pressure sensor|Ultrasonic transduser|Passive IR sensor44
4|Open door|PIR sensor controlled door|Sliding door|Board pattern door|Automatic door
5|Slide|Crank slider mechanism|Ball bearing slides|Servo motor|Synchronous slide
6|Robotic arm movement to off switch|Servo motor|Cylindrical|Jointed arm|555 timer circuit
7|Entertaining source|Digital display|Picking up pictures|LED'S
8|Audio|Robotic voice|MP 3|Buzzer|Vibration  


## DESIGN IDEAS

### DESIGN IDEA-1:

![design idea 1](https://user-images.githubusercontent.com/46934871/52681177-f7aa2680-2f60-11e9-83a6-78a8eb7287e3.jpeg)
###  ADVANCED USELESS MACHINE WITH AUDIO AND MOODY PICTURES

* Advanced 7 switches box
* Robotic arm offs the switch and lifts the picture
* Audio played for each flip of the switch
* LED's indicate the position of the switch for which music is being played
 


### DESIGN IDEA-2:

![cd 2](https://user-images.githubusercontent.com/46934871/52681373-9cc4ff00-2f61-11e9-97bd-66b07215cdb6.jpeg)
###  USELESS MACHINE USING PRINTER

* The printer is used to made useless machine.
* Ribbon cable wires aids in actuating servo motor.
* PID controller is used to move motor .
* Code in arduino interrupts to read photo interrupter and calculates carriage position.



### DESIGN IDEA-3:

![CD 3](https://user-images.githubusercontent.com/46934871/52681472-e1e93100-2f61-11e9-9749-83e9de58e40d.jpeg)
###  USELESS MACHINE WITH SCISSOR LIFT

* Arduino micro ,4x microservos are used.
* Scissor lift is used for the main function to off the switch.Here sliding of scissor makes switch off.
* Some interesting linkages and mechanisms are used to design this machine.
* 2-stage sliding door are used to cover space.



### DESIGN IDEA-4:

![CD 4](https://user-images.githubusercontent.com/46934871/52681550-2aa0ea00-2f62-11e9-872f-010bfe15144b.jpeg)
###  DUAL USELESS MACHINE

* Two sliding robotic arms are used to off the switches like a battle.
* The energy required is more to operate two sliding arms.
  











