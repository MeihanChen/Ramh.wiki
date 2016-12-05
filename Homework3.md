Michael Joseph Brosius,  Meihan Chen,  Yang Ma,  Blake R Revello
1.Project objective and what you expect to see.

The objective for this project is to connect the Alexa. We expect the Raspberry Pi to be able to connect to the website so we can find out Raspberry Pi can use natural language to answer questions from Amazon Alexa service in the future. 

2. We need to set up 

A Raspberry Pi 
An SD Card with a fresh install of Raspbian (tested against build 2015-11-21 Jessie)
An External Speaker with 3.5mm Jack
A USB Sound Dongle and Microphone
A push to make button connected between GPIO 18 and GND

3. Setup procedure

First, set up an Alexa Voice service account at http://developer.amazon.com, and create a new device. Creating a new security profile and under the wed setting, then you should add your IP address of your pi like http://10.109.24.144:5000 for origins and http://10.109.24.144:5000code for return URLs. Also, you need to write down your IP for next step. We must have the Raspeberry Pi ready to be connected to your computer at a later time. It would be ideal to have that information ready. After, you need to open the terminal window. Then, boot your raspberry pi and under pi/dirextroy. You need able to see next line, so you enter “sudo apt-get update”and hit enter. After that, type “sudo apt-get install python-pip” and hit enter. Then, put “pip install cherrypy” and then hit enter to generate the hash. Clone this repo to the git clone. Putting cd AlexaPi/ and sudo ./setup.sh. You need follow instructions and identity information from https://developer.amazon.com/home.html. After that, open a browser, and go to IP like http://10.109.24.144:5000. Login your Amazon account and make sure it can reboot your device. Then, cotent sudo reboot to reboot your raspberry pi. You need put cd AlexaPi/ and 
sudo python main.py in it. When AlexaPi and Raspberry pi connect each other, you finish the installation. Then, relate a button between GPIO 18 and GND. After that, push the button and speak something to detect it can or cannot answer the questions.  

4. Summary and FAQ

To summarize the process of how to set up AlexaPi on Raspberry Pi, you need he required materials (which are listed above). When you format your SD card, make sure to select overwrite erase to format the SD card. To make sure to check the port of your raspberry pi first before you start your putty. Make sure to follow every step, if any step is missing, the program would not work. If your website origin shows nothing on the browser, you need to start all over again and make sure to follow all the steps.
FAQ

1.	Can you use other machinery besides the Amazon Alexa service to make Raspberry Pi speak?
2.	What the meaning of GPIO 18? 
