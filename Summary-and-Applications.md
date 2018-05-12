My project is an embedded system that utilizes an ultrasonic sensor to set a passcode then relay the passcode to turn a motor turns.  

Setting the passcode-
The ultrasonic sensor has three different settings of distances programmed into it: distance between 0 and 15cm, distance between 15 and 30cm , and distance between 30 and 45cm.  When an object (in this case a hand) is put between any of these distances, a corresponding sound will go off in through the piezo, and a number will show on the LCD screen.  The closest distance will have a "1" on the LCD screen and a tone of 100Hz.  The middle distance will have a "2" on the LCD screen and a tone of 300Hz.  The farthest distance will have a "3" on the LCD screen and a tone of 500Hz.  Once this takes place three different times, the LCD screen will read "set system", which will tell the user that the system is set and saves the information.  The user then flips a switch.

Testing the passcode:
Once the switch is flipped, the LCD screen will display "passcode?".  This is asking the user to enter the passcode, which is the 3 hand placements in front of the sensor in the correct order.  Each hand placement will display the corresponding number on the LCD screen and play the corresponding tone on the piezo.  If the passcode is displayed incorrectly, the LCD screen will say "try again".  If the passcode is displayed correctly, then the LCD screen will say "motor on" and the servo motor will turn 180 degrees.


Applications for this system are any systems that normally require a key for entry.  An example of this in the real world would be after the passcode is set, relaying the passcode back would result in unlocking a door.  It could also work to start a car or even unlocking a gate in an exclusive residential development.