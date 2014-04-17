###  GutenPrint-Setup

`sudo apt-get install 	cups 
			foomatic-db`

foomatic-db conflicted with ???

`sudo apt-get remove	foomatic-db` 

`cups-genppdupdate`

`sudo /etc/init.d/cups restart`

`/home/pi/`

`mkdir gutenprint_temp`

`cd gutenprint_temp`

`wget http://sourceforge.net/projects/gimp-print/files/gutenprint-5.2/5.2.10-pre1/gutenprint-5.2.10-pre1.tar.bz2`

`tar xjvf gutenprint-5.2.10-pre1.tar.bz2`

`cd gutenprint-5.2.10-pre1/`

`./configure`


> Configuration Summary:
> ***

> If you have any problems, please report the information below to
> gimp-print-devel@lists.sourceforge.net

> ***
>   Release: gutenprint 5.2.10-pre1 generated on 15 Feb 2014

>   Features:

>     Build CUPS:                                 no

>     Build EPSON inkjet utility:                 yes

>     Build enhanced Print plugin for GIMP:       no

>     Build Ghostscript IJS driver:               no

>     Build Foomatic data:                        yes

>     Build Foomatic 3.x data:                    yes

>     Build test programs:                        yes

>     Build testpattern generator:                yes

>   Installation summary:

>     Installation prefix:                        /usr/local

>     Exec prefix:                                /usr/local (${prefix})

>     Data directory:                             /usr/local/share/gutenprint

>     Library directory:                          /usr/local/lib/gutenprint (/usr/local/lib/gutenprint)

>     XML data directory:                         /usr/local/share/gutenprint/5.2/xml

>     Module directory:                           /usr/local/lib/gutenprint/5.2/modules (/usr/local/lib/gutenprint/5.2/modules)

>     Install sample images:                      yes

>   General configuration:

>     Compiler options:                           -Disfinite=finite  -O6  -Wall -Wcast-align -Wstrict-prototypes -Wmissing-prototypes -Wmissing-declarations -Wnested-externs -Wwrite-strings -Werror-implicit-function-declaration -Winline -Wformat=2 -finline-limit=131072

>     Build static libraries:                     yes

>     Build shared libraries:                     yes

>     Maintainer mode:                            no

>     Use i18n:                                   yes

>     Generate profiling information:             no

>     Generate debugging symbols:                 no

>     Use modules:                                static

>     Use readline libraries:                     yes

>     uname -a output:                            Linux raspberrypi 3.10.25+ #622 PREEMPT Fri Jan 3 18:41:00 GMT 2014 armv6l GNU/Linux

>***
>
> VERY IMPORTANT:
> If you expect to build the CUPS driver or the enhanced Print plugin for
> GIMP, but the output above indicates that that component will not be built,
> it almost certainly indicates that development packages required to build
> that component are not installed on your system.  Please read the README
> file and install the necessary development packages before reporting any
> error to the development team.  Depending upon your operating system version,
> you may have to install packages from the installation medium or over
> the network.

> Finished configuring.  Please review CAREFULLY the configuration summary above.

> Type 'make clean' followed by 'make' to build the package

> then 'make install' to install it.


`make clean`

`make`

`sudo make install`

`sudo adduser pi lpadmin`



Allgemein

`sudo /etc/init.d/cups {start|stop|restart|reload|force-reload}`

Beispiel

`sudo /etc/init.d/cups restart `

Ein cupsctl ohne Parameter gibt die aktuellen Einstellungen aus:

`cupsctl`

Gibt die lokalen Drucker im Netzwerk frei:

`sudo cupsctl --share-printers`

Aktiviert die Möglichkeit CUPS über das Netzwerk zu Administrieren:

`sudo cupsctl --remote-admin`

Aktiviert die automatische Druckervermittlung:

`sudo cupsctl --remote-printers`


***

***


### Gertduino setup on the RPI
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


***

***

### Raspberry Pi-GertDuino Serial communication

see [http://friendsoftheunicorn.net/content/raspberry-pi-gertduino-serial](http://friendsoftheunicorn.net/content/raspberry-pi-gertduino-serial)

`sudo nano /boot/cmdline.txt`

Delete `console=ttyAMA0,115200 kgdboc=ttyAMA0,115200 console=tty1` in

`dwc_otg.lpm_enable=0 console=ttyAMA0,115200 kgdboc=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline rootwait`


