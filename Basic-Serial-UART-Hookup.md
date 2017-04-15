# Basic Serial UART Connection w/ 4 Wire JST SH Cable

The fingerprint scanner requires a serial UART connection and power. The image below provides the pinouts for the fingerprint scanner which was listed in the datasheet:

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/FPS_Pinouts.jpg" title="FPS Pinouts"></div> 

To connect the fingerprint scanner to your computer, it is recommended to connect the JST SH cable to a USB-to-serial converter. Here are the minimum parts you would need to get started:

- [JST SH Jumper 6 Wire Assembly - 8"](https://www.sparkfun.com/products/10361)
- [3.3V FTDI Basic Breakout](https://www.sparkfun.com/products/9873)
- [Mini-B USB cable](https://www.sparkfun.com/products/11301)

Below are the following connections you would need to make JST-SH connector labeled as J2:

    Fingerprint Scanner (Pin #) <-> FTDI 3.3V
     UART_TX (3.3V TTL) (Pin 1) <->   RX
     UART_RX (3.3V TTL) (Pin 2) <->   TX
            GND         (Pin 3) <->   GND
       Vin (3.3V~6V)    (Pin 4) <->   3.3V

# Custom Adapter for FTDI

For a secure connection, it is highly recommended that you make a custom adapter by soldering to the ends of the wire. You would need these additional parts:

- [Straight Breakaway Male Header Pins](https://www.sparkfun.com/products/116) 
- [Heat Shrink](https://www.sparkfun.com/products/9353)

This will ensure that the connection is not loose when inserting it into a standard female header sockets of an FTDI or the RedBoard/Arduino Uno. The cable wire is small compared to the female header socket. A small bump can mess with the serial UART or power between the fingerprint scanner and converter. This may require you to reconnect the FPS to your computer or device. Making an adapter will also provide easy access to the small 4-pin JST-SH connector that is on the fingerprint scanner.

One method is to use break off some straight header pins. The JST-SH cable's stripped wires were soldered to a row of 1x6 header pins so that it can be inserted to the FTDI. Heat shrink was used to reinforce the solder joint. Make sure to remove the JST-SH SMD connector that is on the 4-wire jumper wire assembly. This is the same connector that is on the fingerprint scanner. You should be able to remove the connector easily with your hands without cutting any of the assembly off. The connections for the adapter are based on the pinout of the 3.3V FTDI basic breakout.

If you were using the JST-SH cable, you would be wiring the black wire to pin 1 (next to the notch indicating the polarity on the fingerprint scanner to the Rx pin of your FTDI. For an example of the modified cable assembly, look below:

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/FPS_Hookup.jpg" title="FPS Pinout w/ Custom Adapter for FTDI"></div>

# Demo Software Development Kit (SDK) w/ a FTDI

### Opening and Connecting to the SDK Demo Software

For basic operation with the demo software, I recommend checking out the demo software that is linked in the documents section of the product page. Each demo software is unique to that version of the fingerprint scanner and it might not work with the other versions. After connecting the fingerprint scanner to the FTDI, I was able to utilize all of the features as stated in the datasheet. These features in the demo software are based on the protocol commands.

To use the demo SDK on a computer, you just need to:

1. Download the _SDK_DEMO.exe_ from the product page.
2. Unzip the folder.
3. Go to the directory that it was unzipped, which should look similar to this _...\Fingerprint Scanner GT-511C1R_SDK_20140312\GT-511C1R_SDK_20140312\Program_ .
4. Open the *SDK_DEMO.exe* executable. 
5. Select the COM port that the FTDI enumerated COM number in the serial port number's drop down menu. _Note: available COM ports range from COM3 to COM10. If your USB-to-serial converter enumerates to a number higher than that, you would need to go to your computer's device manager to force it to a lower COM port number._
6. Click on the _Open_ button.

The image below shows how the _SDK_DEMO.exe_ looks like before connecting:

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/DirectoryOpenSDK.jpg" title="Directory and SDK_DEMO Open"></div>

Once the demo SDK has been opened it will look like this:

<div align="center"><img src="https://github.com/bboyho/Fingerprint_Scanner-TTL/blob/master/Documentation/FTDI_SDK.jpg" title="FPS opened w/ 3.3V FTDI"></div>

The _FirmwareVersion_ and the _DeviceSN_ might be different depending on the manufacturer and the serial number that it was assigned.

### Enrolling

To enroll a fingerprint to the module, you would need to enroll your finger three times for the ID before the scanner can save it as a template. The template will have a number associated with the fingerprint scanner and it will be saved in its local database.