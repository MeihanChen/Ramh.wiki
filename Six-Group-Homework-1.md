1. project objective and what you expect to see.
  The project objective is to connect an LED light to the Raspberry Pi to make it light up.

2. components needed (or software required- where to download, etc.)
	The components needed are Raspberry Pi, T-cobbler, circuit board, resistor, SD card writer, power for the Raspberry Pi (battery), the LED, and jumper wires. The software needed is the SD card writer which is found on blackboard. 

3. setup procedure
	To start the process of lighting up the LED light, the jumper wires need to connect to breadboard by pushing the LED’s legs into the 40-Pin GPIO Header. The next step is to turn on the Raspberry Pi and open a terminal window. After this, you need to create a new text file by typing “nano LED.py.” The code that follows this is:
	import RPi.GPIO as GPIO
	import time
	GPIO.setmode (GPIO.BCM)
	GPIO.setwarnings (False)
	GPIO.setup (18, GPIO. OUT)
	print “LED on”
	GPIO.output (18, GPIO. HIGH)
	time.sleep (1)
	print “LED off”
	GPIO.output (18, GPIO. LOW)
After this, you save the code and exit the text editor by using “Ctrl x” then “y” then “enter”. The next step is to run the code by typing “sudo python LED.py” This concludes how to set up the LED light and it is now able to turn on and off. 
	The calculation of how many volts are travelling through the wires ends up being 9-2.2 V on the left side and 2.2 V on the right side.

4. summary and FAQ
	To summarize the process of turning on the LED light using Raspberry Pi, you need the required materials (which are listed above). The legs of the LED, the battery, and the T-cobbler have to be connected to the breadboard in order for the LED to light up. Through going through this process, we learned what code needed to be used to light the LED light, how many volts are travelling through the wires, and how vital the 40-Pin GPIO header is in this process.
FAQ:
Does the size of the battery effect the brightness of light?
What is the amount of voltage running through the Raspberry Pi?
Can you use other machinery besides the Raspberry Pi to light up the LED?

Group Members: Kelly Dickinson, Meihan Chen, Lanxiang Wang, Xianqi Cheng
