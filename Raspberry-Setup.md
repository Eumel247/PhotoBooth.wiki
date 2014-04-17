==========================**GutenPrint-Setup**==========================

`sudo apt-get install 	cups 
			foomatic-db`

`sudo apt-get remove	foomatic-db` (foomatic-db conflicted with ???)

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
>         Build Foomatic 3.x data:                yes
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

