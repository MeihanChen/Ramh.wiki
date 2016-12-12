Michael Joseph Brosius, Meihan Chen, Yang Ma, Blake R Revello

**1. Project objective and what you expect to see.** 

1.MQTT basically means that one device can communicate to many devices and many devices can communicate with one device. It is used for small devices.

2.The objective for this project is your Raspberry Pi can communicate with another raspberry pi. We expect the Raspberry Pi to be able to connect to the MQTT, so we can find out Raspberry Pi can use it to communicate with another Raspberry in the future.

**2.We need to set up**

1. Your raspberry pi
2. A friend with a raspberry pi
3. A windows laptop or computer
4. a way to connect your raspberry pi to the same wifi internet as your computer
5. The program: puTTy configuration- to communicate with the raspberry pi

**3. Setup and Test Procedures**

1.     Connect the Raspberry Pi to a Windows computer using the usb serial cable.

2.     Find the IP address of your Raspberry Pi and enter it into the device manager.

3.     Open putty

4.     Log in to raspberry pi

5.     Line by line, copy and paste this code into putty

       a.     mkdir mosquitto

       b.     cd mosquitto

       c.     wget http://repo.mosquitto.org/debian/mosquitto-repo.gpg.key

       d.     sudo apt-key add mosquitto-repo.gpg.key

       e.     cd /etc/apt/sources.list.d/

       f.      sudo wget http://repo.mosquitto.org/debian/mosquitto-jessie.list

       g.     sudo apt-get install mosquitto git python-pip

6.     next, enter “service mosquitto status” making sure the result says it is active and connected.

7.     Line by line, enter

       a.     sudo pip install paho-mqtt

       b.     cd /home/pi/mosquitto

       c.     git clone https://github.com/pradeesi/MQTT_Broker_On_Raspberry_Pi

       d.     cd MQTT_Broker_On_Raspberry_Pi

       e.     nano  publisher.py

       f.      nano subscriber.py

8.     in two separate putty screens with mosquito installed, enter the following separate codes 

      a.     python subscriber.py and

      b.     python  publisher.py

9.     in the publisher screen, change the message line (saying hello putty) to another message.

10.  You can change the topic (the line saying test), so the conversation is somewhat more private, as the only people who enter the topic into the subscriber screen can see the message sent by the publisher.

**4.Summary and FAQ**

1. If sudo apt-get install mosquitto git python-pip does not work, then press sudo apt-get dist-upgrade.
2. If any step is missing, then the whole thing need to be restart. So make sure to follow all the steps.
3. A lot need to be download in some steps, if the window stops, we can just wait for the downloading.
4. Not like last time, this time we need to use ip address to start the putty.

