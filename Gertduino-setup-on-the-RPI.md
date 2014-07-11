[http://www.raspberrypi-spy.co.uk/2013/12/gertduino-getting-started-tutorial-hello-world/](http://www.raspberrypi-spy.co.uk/2013/12/gertduino-getting-started-tutorial-hello-world/)

or [UserManual Gertduino 5.6](http://www.element14.com/community/docs/DOC-64534/l/user-manual-for-gertduino-board) page 17ff


`cd /boot`

`sudo nano config.txt`

safe-mode must be disabled, because GertDuino grounds Pin5

`avoid_safe_mode=1` 

`sudo apt-get update`

`sudo apt-get install arduino`

`cd /tmp`

`wget http://project-downloads.drogon.net/gertboard/avrdude_5.10-4_armhf.deb`

`sudo dpkg -i avrdude_5.10-4_armhf.deb`

`sudo chmod 4755 /usr/bin/avrdude`

Initialize the clock

`avrdude -qq -c gpio -p atmega328p -U lock:w:0x3F:m -U efuse:w:0x07:m -U lfuse:w:0xE7:m -U hfuse:w:0xD9:m`

Arduino IDE Integration: [http://projects.drogon.net/raspberry-pi/gertboard/arduino-ide-installation-isp/](http://projects.drogon.net/raspberry-pi/gertboard/arduino-ide-installation-isp/)

`cd /tmp`

`wget http://project-downloads.drogon.net/gertboard/setup.sh`

`chmod +x setup.sh`

`sudo ./setup.sh`

`sudo reboot`


Gertduino Examples from [Element 14](http://www.element14.com/community/community/raspberry-pi/raspberry-pi-accessories/gertduino)

`cd /home/pi`

`wget http://www.element14.com/community/servlet/JiveServlet/downloadBody/64547-102-2-287143/gertduino.zip`

`unzip gertduino.zip`

BLINK-Beispiel

`cd gertduino`

`cd blink`

The hex file for this has already been created but you can use the “make” command to re-compile it

`make` 

`chmod 777 program_328`

`./program_328 blink.hex`

After trying to teach the RPi and the Gertduino talk to each other the ATMEGA328 crashed...

[http://friendsoftheunicorn.net/content/raspberry-pi-gertduino-serial](http://friendsoftheunicorn.net/content/raspberry-pi-gertduino-serial)

Reconfiguration of the RPi and Atmega setup:

[http://friendsoftheunicorn.net/content/gertduino-setup](http://friendsoftheunicorn.net/content/gertduino-setup)

`cd gertduino/avrdude ./avrsetup`

`1`

`avrdude -qq -c gpio -p atmega328p -U lock:w:0x3F:m -U efuse:w:0x07:m -U lfuse:w:0xE7:m -U hfuse:w:0xD9:m`
