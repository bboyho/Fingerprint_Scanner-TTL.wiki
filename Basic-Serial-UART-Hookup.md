**Basic Serial UART Connection w/ 4 Wire JST SH Cable**

The fingerprint scanner requires a serial UART connection and power. The datasheet lists the pinouts for the fingerprint scanner which is shown below:

![FPS_Pinouts.jpg](https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/FPS_Pinouts.jpg)

To connect the fingerprint scanner to your computer, I recommend connecting the JST SH cable to a USB-to-serial converter. I recommend using a 3.3V FTDI  [ [https://www.sparkfun.com/products/9873](https://www.sparkfun.com/products/9873) ] as the USB-to-serial converter and a mini-B USB cable [ [https://www.sparkfun.com/products/11301](https://www.sparkfun.com/products/11301) ]. You would need to make the following connections:

    Fingerprint Scanner (Pin #) <-> FTDI 3.3V
     UART_TX (3.3V TTL) (Pin 1) <->   RX
     UART_RX (3.3V TTL) (Pin 2) <->   TX
            GND         (Pin 3) <->   GND
       Vin (3.3V~6V)    (Pin 4) <->   3.3V

For a secure connection, I recommend soldering the ends of the wire to some header pins
like the straight breakaway male header pins [ [https://www.sparkfun.com/products/116](https://www.sparkfun.com/products/116) ] so that the connection is not loose when inserting it into a standard female header sockets of an FTDI or the RedBoard/Arduino Uno. The wire is small compared to the female header socket. A small bump can mess the connection between the fingerprint scanner and your device. This will provide easy access to the small 4-pin JST-SH connector that is on the fingerprint scanner.

After checking the connections of the scanner in the datasheet, I soldered connections from the JST-SH connector labeled J2 from the scanner to the header pins. I used some heat shrink in order to use it with the FTDI to reinforce the solder joint. As a note, make sure to remove the JST-SH SMD connector that is on the 4-wire jumper wire assembly. This is the same connector that is on the fingerprint scanner. You should be able to remove the connector easily with your hands without cutting any of the assembly off. The connections for the adapter are based on the footprint of the 3.3V FTDI basic breakout.

Note: If you were using the JST-SH cable, you would be wiring the black wire to pin 1 (next to the notch indicating the polarity on the fingerprint scanner to the Rx pin of your FTDI. For an example of the modified cable assembly, look below:

![FPS_Hookup.jpg](https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/FPS_Hookup.jpg)

_Demo Software Development Kit (SDK) w/ a FTDI_

For basic operation with the demo software, I recommend checking out the demo software that is linked in the documents section of the product page. Each demo software is unique to that version of the fingerprint scanner and it might not work with the other versions. After connecting the fingerprint scanner to the FTDI, I was able to utilize all of the features as stated in the datasheet. These features in the demo software are based on the protocol commands.

To operate on a computer using the SDK, just open the *SDK_DEMO.exe* executable, select the COM port that the FTDI enumerated to from the serial port number's drop down menu, and click on the Open button. The available COM ports range from COM3 to COM10. If your USB-to-serial converter enumerates to a number higher than that, you would need to go to your computer's device manager to force it to a lower COM port number. To enroll a fingerprint to the module, you would need to enroll your finger three times for the ID before the scanner can save it as a template. The template will have a number associated with the fingerprint scanner and it will be saved in its local database.