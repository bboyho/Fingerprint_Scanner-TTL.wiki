**Troubleshooting**

*1.) Scanner Not Recognizing your Fingers?*

There have been issues trying to enroll with the Arduino example code. This is usually due to fingers being dry and not having good contact on the scanner. The timing of your finger on the scanner is a little tricky too. I had to try enrolling a few times before it was able to enroll or identify my finger. This is common with any fingerprint scanner like the one that is on a smartphone. Try re-enrolling your finger.

If you see this error in the SDK demo software, you probably did not place your finger on the fingerprint scanner sufficiently for each enrollment or did not have good contact:

    The enrollment is failed!

Try placing your finger exactly the same for all three enrollments and ensure that your finger has good contact against the scanner.

*2.) Hardware Connections*

Also, make sure that there are no loose connections. The last thing to check is the connection between your scanner and Arduino. Each of the fingerprint scanners use the same command protocols so the Arduino example code in the Instructables tutorial can be used for any of the scanners.

*3.) Arduino Due?*

Unfortunately, the Arduino example code does not work with the Arduino Due. You would need to modify the code and use it with the hardware serial UARTs because the Arduino Due does not support software serial. This might explain why there are compilation errors with the example code using the Arduino Due board definition [http://forum.arduino.cc/index.php?topic=142902.0](http://forum.arduino.cc/index.php?topic=142902.0) .

warm to touch... don't turn it on for so loong....


**Dimensions**

The dimensions do not seem to be listed in the datasheet for the GT-511C3. The size should be the same as the GT-5111R model => [ pg 37 - [https://cdn.sparkfun.com/datasheets/Sensors/Biometric/GT-511C1R_datasheet_V2-2016-10-25.pdf](https://cdn.sparkfun.com/datasheets/Sensors/Biometric/GT-511C1R_datasheet_V2-2016-10-25.pdf) ]. 

**3D Model**

There is a 3D model in SparkFun's GitHub repository located here for the fingerprint scanner => [https://github.com/sparkfun/3D_Models/tree/master/products/11792](https://github.com/sparkfun/3D_Models/tree/master/products/11792)