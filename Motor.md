This wiki page reflect both the pins from the motors and how to activate the motors. This should be used in the main code to direct the motors.  
There should also be accounted for the batteries voltage in the speed of the drivers. See [this](https://www.pololu.com/docs/0J63/3.8) for more information on this part.  
For the direction LOW drives the motor forward, HIGH drives it in reverse.  
The speed is controlled via PWM.  
Digital pin 15, or PB1, controls the right motor direction ().   
Digital pin 16, or PB2, controls the left motor direction.  
Digital pin 9, or PB5, controls the right motor speed with PWM.  
Digital pin 10, or PB6, controls the left motor speed with PWM.  
Source: https://www.pololu.com/docs/0j63/3.3
