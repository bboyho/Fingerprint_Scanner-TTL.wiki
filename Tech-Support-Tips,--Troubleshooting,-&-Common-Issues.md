# Troubleshooting


### 1.) The fingerprint's green LED indicates that it is powered and the connection is correct. However, there fingerprint scanner is not responding to any of the commands.

Make sure that there are no loose connections. Each of the cable's wire is relatively thin compared to the Arduino's socket. A small bump can break the connection requiring you to restart the Arduino. Make sure that you are also connecting the fingerprint scanner to your device correctly based on the Arduino model that you are using.

### 2.) Scanner not recognizing your fingers when enrolling?

There can be issues trying to enroll when using the Arduino example code. This is usually due to fingers being dry and not having good contact on the scanner. The finger has to have the same pressure applied and be placed in the same position for all three enrollments. The timing of your finger on the scanner is a little tricky too. I had to try a few times before it was able to enroll my finger. This is common with any fingerprint scanner like the one that is on a smartphone. If you see this error in the SDK demo software, you probably did not place your finger on the fingerprint scanner sufficiently for each enrollment:

    Failed to capture second finger

or 

    The enrollment is failed!

Try again by placing your finger on the scanner, resetting the Arduino, and following the output in the serial monitor. 

### 3.) Scanner not recognizing your fingers when verifying?

If you are trying to verify a fingerprint, make sure to place the finger on the scanner just like when it was enrolled. The same conditions for scanning a fingerprint apply as explained above for enrolling.

### 4.) Will the GT-511C1R fingerprint scanner work with the FPS_GT511C3 library?

Yes, it will. It has been tested. Each of the fingerprint scanners use the same command protocols so the Arduino example code can be used for any of the scanners. However, the library will not be compatible if you using a different scanner that is not manufactured by ADH-Tech.

### 5.) Can I use an Arduino Due?

Unfortunately, the Arduino example code does not work with the Arduino Due. You would need to modify the code and use it with the hardware serial UARTs because the Arduino Due does not support software serial. This old forum post might explain why there are compilation errors with the example code using the Arduino Due board definition [http://forum.arduino.cc/index.php?topic=142902.0](http://forum.arduino.cc/index.php?topic=142902.0) .

### 6.) What are the dimensions of the fingerprint scanner?

The dimensions do not seem to be listed in the datasheet for the GT-511C3. The size should be the same as the GT-5111R model on [pg 37 of the datasheet](https://cdn.sparkfun.com/datasheets/Sensors/Biometric/GT-511C1R_datasheet_V2-2016-10-25.pdf). 

### 7.) Is there a 3D Model?

There is a 3D model in SparkFun's GitHub repository located here for the fingerprint scanner => [https://github.com/sparkfun/3D_Models/tree/master/products/11792](https://github.com/sparkfun/3D_Models/tree/master/products/11792) .

### 8.) I soldered to the back of the fingerprint scanner and none of the Arduino examples work.

Those pins are broken out if you wanted to connect the fingerprint scanner directly to the USB port. The USB data lines are different from a serial UART protocol. If you are using the Arduino examples for your project, it is recommended to connect to the JST SH connector. If you are interested in plugging the scanner directly to your computer's COM port, feel free to test it out and experiment. It has been tested to work with the [GT-511C1 model](https://www.sparkfun.com/products/retired/11836). Using a multimeter and testing it out here what was found:

To connect the GT-511C1 fingerprint scanner with the demo software and your computer's USB port, you can connect the pins on the back of the board labeled with J1 directly to the USB port of your computer. I used a [micro-B breakout board](https://www.sparkfun.com/products/12035) and a [USB micro-B to A cable](https://www.sparkfun.com/products/10215). Here are the connections that you would need to make:

    Fingerprint Scanner <=> USB Connector
    Shield (left most pin)  <=> USB Shield (not necessary if you use a USB breakout board)
    GND                     <=> GND (Standard USB Black Wire)
    D+                       <=> D+ (Standard USB Green Wire)
    D-                       <=> D- (Standard USB White Wire)
    Vcc (square pin)         <=> 5V (Standard USB Red Wire)

By connecting to your computer, it will show up as a USB Mass Storage Device on My Computer ("Gingy Disk" is the name of the Removable Storage Device).

_Note: Certain USB Cables have D- as green and D+ as white. For an example of making your cable assembly, check out the images in the [Google Drive](https://drive.google.com/open?id=0B0jwgLkjMWzDSnVtc2tVMllYS1E). The images provided shows the non-standard colors wired up for the data lines with a USB connector. If the fingerprint scanner is not recognized by your computer in the device manager or there is a warning message, try reversing the data pins on the fingerprint scanner and it should enumerate properly._

### 9.) My fingerprint scanner is getting warm to the touch.

This is normal. The fingerprint scanner can get warm to the touch if you are using the basic example code and constantly scanning for a fingerprint. When completing your project, try turning off the fingerprint scanner's blue LED or write a condition statement to identify a fingerprint only after pressing a button. You can also try to use an input voltage of 3.3V.
