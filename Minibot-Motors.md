L298N Drivers

Each OUT pair connects to motor wire pair
- OUT1 - red
- OUT2 - green
- OUT3 - yellow
- OUT4 - blue

Power
- VCC - motor power
- GND - ground
- 5V - 5 volt

Control
- ENA - set to high to run motor
- ENB - set to high to run motor
- In1 - connect to Arduino
- In2 - connect to Arduino
- In3 - connect to Arduino
- In4 - connect to Arduino

Stepper motor library

constructor: Stepper (stepsPerRevolution, In1Port, In2Port, In3Port, In4Port)