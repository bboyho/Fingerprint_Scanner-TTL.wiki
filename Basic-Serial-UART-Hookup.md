# Basic Serial UART Connection w/ 4 Wire JST SH Cable

The fingerprint scanner requires a serial UART connection and power. The image below provides the pinouts for the scanner which was listed in the datasheet:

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

This will ensure that the connection is not loose when inserting it into a standard female header sockets of an FTDI or the RedBoard/Arduino Uno. The cable wire is small compared to the female header socket. A small bump can mess with the serial UART or power between the fingerprint scanner and converter. This may require you to reconnect the scanner to your computer or device. Making an adapter will also provide easy access to the small 4-pin JST-SH connector that is on the scanner.

One method is to break off a row of 1x6 straight header pins. The JST-SH cable's stripped wires were soldered to the male header pins so that it can be inserted into a FTDI. Heat shrink was used to reinforce the solder joint. _Note: Make sure to remove the JST-SH SMD connector that is on the 4-wire jumper wire assembly. This is the same connector that is on the fingerprint scanner. You should be able to remove the connector easily with your hands without cutting any of the assembly off._ 

If you were using the JST-SH cable, you would be wiring the black wire to pin 1 (next to the notch indicating the polarity on the scanner) to the Rx pin of your FTDI. Look below for an example of the modified cable assembly:

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/FPS_Hookup.jpg" title="FPS Pinout w/ Custom Adapter for FTDI"></div>

Once you have connected the fingerprint scanner and FTDI to your computer, the green LED will light up. This indicates that the fingerprint scanner is powered.

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/FTDIFPSPower.jpg" title="FTDIFPSPower"></div>

# Demo Software Development Kit (SDK) w/ a FTDI

### Opening and Connecting to the SDK Demo Software

For basic operation with the demo software, it is recommended to download the demo software that is linked in the documents section of the product page. Each demo software is unique to that version of the scanner and it might not work with the other versions. After connecting the fingerprint scanner to the FTDI, I was able to utilize all of the features as stated in the datasheet. These features in the demo software are based on the protocol commands.

To use the demo SDK on a computer:

1. Download the _SDK_DEMO.exe_ from the product page.
2. Unzip the folder.
3. Go to the directory that it was unzipped, which should look similar to this: _...\Fingerprint Scanner GT-511C1R_SDK_20140312\GT-511C1R_SDK_20140312\Program_ .
4. Open the *SDK_DEMO.exe* executable. 
5. Select the COM port that the FTDI enumerated COM number in the Serial Port Number's drop down menu. _Note: The available COM ports range from _COM3_ to _COM10_. If your USB-to-serial converter enumerates to a number higher than that, you would need to go to your computer's device manager to force it to a lower COM port number._
6. Click on the _Open_ button.

The image below shows how the _SDK_DEMO.exe_ looks like before connecting:

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/DirectoryOpenSDK.jpg" title="Directory and SDK_DEMO Open"></div>

Once the demo SDK has been opened it will look like this:

<div align="center"><img src="https://github.com/bboyho/Fingerprint_Scanner-TTL/blob/master/Documentation/FTDI_SDK.jpg" title="FPS opened w/ 3.3V FTDI"></div>

The _FirmwareVersion_ and _DeviceSN_ might be different depending on the manufacturer and serial number that it was assigned. We will go over two features that are frequently used in this section. If you are interested, feel free to experiment and test the other features.

### Enrolling

To enroll a fingerprint to the module, you would need to enroll your finger three times for the ID before the scanner can save it as a template. The blue LED will light up to begin reading your fingerprint:

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/FTDIFPSScan.jpg" title="Scanning"></div>

To enroll a fingerprint:

1. Select an ID that has no fingerprint template stored by adjusting the number in the _ID:_ field. For this example, we will assume that there is nothing in template _"0"_ .
2. Press the _Enroll_ button. The _SDK_Demo.exe_ will respond in the _Result:_ output by requesting _"to input finger1!"_
3. Place a finger on the FPS. The output will state that it is _"Processing Fingerprint..."_
4. Remove your finger when it asks for _"to input finger2!"_
5. Place and remove your finger until the FPS has successfully read your fingerprint 3x.
6. A notification will be provided when you have enrolled your fingerprint successfully. For template _0_, it will respond by saying: _"Enroll Ok (ID=0)!"_ At this point, the fingerprint scanner's blue LED will turn off.

If the scanner is not able to recognize a unique fingerprint or detect the finger that was placed on the scanner, it will stop the enrollment and respond with a _"timeout!"_ . If the scanner is not able to recognize the fingerprint at anytime during the enrollment, you will receive a response: _"The enrollment is failed!"_ Make sure that there is sufficient contact with the scanner and that the finger is placed in the same position during enrollment.

The template will have a number associated with the fingerprint scanner and it will be saved in its local database. 

### Identifying

After enrolling, you will want to test to see if the fingerprint can be identified. To test and verify, press on the _Identify(1:N)_ . The blue LED will being to light up and a request to _"Input finger!"_ The SDK_DEMO.exe will check through the local database to see if it can recognize fingerprint against the saved fingerprint templates. If successful, it will respond with an ID that matches and the time it took to identify: _"ID=0: 546ms;"_