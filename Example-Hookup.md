**Basic Serial UART Connection w/ 4 Wire JST SH Cable**

For a secure connection, I recommend soldering the ends of the wire to some header pins
[like these [https://www.sparkfun.com/products/116](https://www.sparkfun.com/products/116) ] so that the connection is not loose when inserting it into a standard female header sockets on an FTDI or the RedBoard/Arduino Uno. This will provide easy access to the small 4-pin JST-SH connector that is on the fingerprint scanner.

After checking the connections of the scanner in the datasheet, I soldered connections from the JST-SH connector labeled J2 from the scanner to the header pins. I used some heat shrink in order to use it with the FTDI to reinforce the solder joint. As a note, make sure to remove the JST-SH SMD connector that is on the 4-wire jumper wire assembly. This is the same connector that is on the fingerprint scanner. You should be able to remove the connector easily with your hands without cutting any of the assembly off. The connections with the header pins are based on the footprint of the 3.3V FTDI basic breakout [https://www.sparkfun.com/products/9873](https://www.sparkfun.com/products/9873) w/ a mini-B cable [https://www.sparkfun.com/products/11301](https://www.sparkfun.com/products/11301) :

    Pin #    Fingerprint Scanner    <-> FTDI 3.3V
    1          UART_TX (3.3V TTL)   <->   RX
    2          UART_RX (3.3V TTL)   <->   TX
    3          GND                  <->   GND
    4          Vin (3.3V~6V)        <->   3.3V

Note: If you were using the JST-SH cable, you would be wiring the black wire to pin 1 (next to the notch indicating the polarity on the fingerprint scanner to the Rx pin of your FTDI. For an example of the modified cable assembly, I suggest checking out the images from our Google drive:

![GT-511C3 pinouts.jpg](https://lh3.googleusercontent.com/xJqUtMbGeIfAjdGaDC2V0yYDJ_WmQYxXFun0_UwVOadxht8EvZ1vH7lPzy3w0MJLMh5ZJ52OGsQNrHA=w1360-h637-rw)
![FPS Connection.jpg](https://lh4.googleusercontent.com/_yZAInXYZ2_JLwd6gPWYvBLSDck7uASO3zhU4btIl100B_FtKfJR679NtIA4_j66ALPu1XtIcb_sAqA=w1360-h637-rw)

[https://drive.google.com/open?id=0B0jwgLkjMWzDfnktUkt5ekQxQi1TcXk3QnhMN2J0Q3VXT2Y4NXRZdG9wa05EemZjY0dCazg](https://drive.google.com/open?id=0B0jwgLkjMWzDfnktUkt5ekQxQi1TcXk3QnhMN2J0Q3VXT2Y4NXRZdG9wa05EemZjY0dCazg)

_Demo Software Development Kit (SDK) w/ a FTDI_

For basic operation with the demo software, I recommend checking out the demo software that is linked in the documents section of the product page. Each demo software is unique to that version of the fingerprint scanner and it will not work with the other versions. After connecting the fingerprint scanner to the FTDI, I was able to utilize all of the features as stated in the datasheet. These features in the demo software are based on the protocol commands.

To operate on a computer using the SDK, just open the SDK_DEMO.exe executable, select the COM port that the FTDI enumerated to from the serial port number's drop down menu, and click on the Open button. You would need to enroll your finger three times for the ID before the scanner can save it as a template.