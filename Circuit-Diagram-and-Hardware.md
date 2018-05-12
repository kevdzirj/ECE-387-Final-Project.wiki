This shows the circuitry of the system.  

The ultrasonic sensor is shown by the small rectangular symbol towards the right of the picture.  The sensor has 4 pins:  This has 4 pins: VCC (Power), ground, Echo, and Trig.  The VCC is connected to 5V.  The ground is connected to ground.  The trig pin is connected to pin 8 of the Arduino, and the echo pin is connected to pin 9.  The echo pin acts as an output pin, and the trig pin is an input pin.  The ultrasonic sensor works by setting the trig pin from low to high, which sends out a pulse that starts an internal clock.  Once the internal clock is activated, the ultrasonic sensor can start to detect an object.

The piezo speaker is shown as the circular item on the right side of the diagram.  This has two pins: power and ground.  Ground is connected to the ground pin on the Arduino, and the VCC pin is connected to digital pin 6 that is triggered when digitalWrite() is set to high.

The switch is shown in the middle of the breadboard on the diagram.  It has 3 pins: the first pin is connected to ground, the second pin is connected to digital pin 13, and the third pin is connected to power.  When the switch is triggered, the output is chargedof it to either high or low.

The Liquid Crystal Display (LCD) is located to the top left of the diagram and also has a 10K potentiometer that goes with it.  The LCD screen has 16 pins: the first is ground, the second is power, the third displays the contrast pin, the fourth selects a register, the fifth is the read and write pin, the sixth is the enable pin, the seventh through fourteenth pins are the data pins, the fifteenth pin is the anode pin, and the sixteenth pin is the cathode pin. Below is a diagram that shows this.  The LCD pins that were used for this project required the first 6 pins and the last two pins in order for it to work.  The potentiometer has three pins: ground, power, and a pin that is connected to the third pin of the LCD screen.  This controls the contrast of the LCD screen, and a person can turn the knob of the potentiometer in order to clarify the LCD screen.

Finally, the servo motor on the top right of the diagram has a digital pin that is connected to pin 10 on the Arduino, a power pin, and a ground pin.



![](https://github.com/kevdzirj/ECE-387-Final-Project/blob/master/ECE%20387%20individual%20circuit%20diagram.PNG)
