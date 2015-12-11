#Hardware Controller:#
The Controller is an Arduino Uno with an LCD-Shield. The LCD is an generic 16 Character by 2 Line LCD. On Analog Pin 1 and 2 Line go to the Hub behind the Wall, Analog Pin 3 is used for the Display Keys.

***

#Switch Hub:#
The Hub is basically just a Set of Voltage dividers, made out of 2kOhm Resistors who a connected in series. The 5 Volt of the Arduino are Divided by 3. The Tap for the Controller is one Resistor up from the Ground side of the Divider. The Start Buttons are connected in Parallel to the Resistor on the 5 Volt side of the Divider. The Stop Button is contented in Parallel to the Ground side Resistor. Our ADC Reading have been 105 for Stop, 517 for Start and 685 in Idle.  