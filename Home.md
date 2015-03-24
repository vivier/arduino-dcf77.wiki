How to process the DCF77 signal with an arduino.


You need an arduino and a DCF77 receiver board.

My DC77 receiver board comes from Conrad:

http://www.conrad.com/ce/en/product/641138/DCF-receiver-board

DCF77 pin 1 -> GND arduino
DCF77 pin 2 -> 5V  arduino
DCF77 pin 3 -> D2  arduino

![](http://blog.vivier.eu/public/.branchement_m.jpg)

In the file [dcf77.pde](https://github.com/vivier/arduino-dcf77/blob/master/dcf77.pde), set the MODE to 0 to have a readable output on the arduino serial port.