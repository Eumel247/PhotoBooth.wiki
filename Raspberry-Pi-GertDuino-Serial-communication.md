see [http://friendsoftheunicorn.net/content/raspberry-pi-gertduino-serial](http://friendsoftheunicorn.net/content/raspberry-pi-gertduino-serial)

`sudo nano /boot/cmdline.txt`

Delete `console=ttyAMA0,115200 kgdboc=ttyAMA0,115200 console=tty1` in

`dwc_otg.lpm_enable=0 console=ttyAMA0,115200 kgdboc=ttyAMA0,115200 console=tty1 root=/dev/mmcblk0p2 rootfstype=ext4 elevator=deadline rootwait`


***


`sudo apt-get install minicom`

[http://storyhub.actionaid.org/forums/viewtopic.php?t=67479&p=532856](http://storyhub.actionaid.org/forums/viewtopic.php?t=67479&p=532856)

`minicom -b 9600 -D /dev/ttyAMA0`

.ino:

`void setup(){
  Serial.begin(9600);
}
void loop() {
  Serial.println("Is there anybody out there?");
}`

[Changing the CPU frequency of the 328 to 16MHz](http://storyhub.actionaid.org/forums/viewtopic.php?t=65307&p=480503)

`/usr/share/arduino/hardware/arduino/boards.txt`

`gert328.build.f_cpu=12000000L`

to

`gert328.build.f_cpu=16000000L`


