# How to process the DCF77 signal with an arduino.

You need an arduino and a DCF77 receiver board.

My DCF77 receiver board comes from Conrad:

http://www.conrad.com/ce/en/product/641138/DCF-receiver-board

![DCF77 receiver board](http://blog.vivier.eu/public/recepteur_DCF77.JPG)

* DCF77 pin 1 -> GND arduino
* DCF77 pin 2 -> 5V  arduino
* DCF77 pin 3 -> D2  arduino

![The boards](http://blog.vivier.eu/public/.branchement_m.jpg)

In the file [dcf77.pde](https://github.com/vivier/arduino-dcf77/blob/master/dcf77.pde), set the MODE to 0 to have a readable output on the arduino serial port.

You will have a nice (french) digital watch:

![Arduino human readable serial output](http://blog.vivier.eu/public/.ttyUSB0_m.jpg)

But if you set MODE to 1, the arduino will output data in the [MEINBERG](http://www.meinberg.de/english/specs/timestr.htm) format, usable to synchronise an NTP server

The NTP server configuration is as following:

1 Create a softlink between /dev/ttyUSB0 and /dev/refclock.
  You must create it at every boot except if you write the good udev rule to do that.

    ln -s /dev/ttyUSB0 /dev/refclock-0

2 Configure NTP to use the MEINBERG DFC77 protocol

    server 127.127.8.0 mode 2
    fudge 127.127.8.0 stratum 1

3 restart NTP:

    service ntp restart

![NTP output](http://blog.vivier.eu/public/.ntp_m.jpg)

Usefull link: [http://www.ardiehl.de/dcf77usb](http://www.ardiehl.de/dcf77usb)