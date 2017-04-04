_Demo Software Development Kit (SDK) w/ an Arduino Microcontroller_

Testing this with an Arduino Uno and the serial passthrough code [https://learn.sparkfun.com/tutorials/xbee-shield-hookup-guide#example-communication-test](https://learn.sparkfun.com/tutorials/xbee-shield-hookup-guide#example-communication-test), I was able to connect to the SDK demo software. This might be another alternative if you not have a 3.3V FTDI to connect to your fingerprint scanner. You just need to make sure that have the correct logic level translation, are selecting a COM port that is lower than COM10 (the lower COM number, the better; COM3 is the lowest that you can use), and selecting a baud rate of 9600 in the SDK demo software. 

_Arduino Example Code w/ FPS_GT511C3 Library_ 

If you were using a microcontroller with the fingerprint scanner, you would need to write code based off of the demo software and the protocol commands. Luckily, there was someone in the community that wrote some example code to blink the blue LED, enroll, and identify the fingerprint that was saved in a template. The library is limited in the functionality compared to the SDK demo software but is sufficient enough for basic use. It is posted in a GitHub Repository [https://github.com/sparkfun/Fingerprint_Scanner-TTL](https://github.com/sparkfun/Fingerprint_Scanner-TTL) . This code works with the GT511C3 and GT511C1R. This code is incomplete and would require more code to utilize all the features of the fingerprint scanner like in the SDK.
Here are the connections that you would need to make using a bi-directional logic level converter [https://www.sparkfun.com/products/12009](https://www.sparkfun.com/products/12009):

    Pin #    Fingerprint Scanner     <-> Logic Level Converter <-> Arduino Uno
    1          UART_TX (3.3V TTL)    <->      LV4 <-> HV4            <->  RX (pin 4)
    2          UART_RX (3.3V TTL)    <->       LV1 <-> HV1           <->  TX (pin 5)
    3          GND                    <->       GND <-> GND         <->     GND
    4          Vin (3.3V~6V)         <->           HV                <->      5V
                                                  LV                    <->     3.3V

_Software Serial with the Arduino Mega 2560_

The demo code was designed for the Atmega328P on the Arduino Uno. If you were using it with an Arduino Mega2560, you would need to re-configure the software serial pin definitions. The reason why is because not all the pins on the Arduino Mega can support change interrupts for a serial Rx pin as stated in the limitations => [https://www.arduino.cc/en/Reference/SoftwareSerial](https://www.arduino.cc/en/Reference/SoftwareSerial). Just change this section of code on line 18:

     FPS_GT511C3 fps(4, 5); //software serial pins for Arduino's / Atmega328P's

to

    FPS_GT511C3 fps(10, 11); //software serial acceptable pin for the Arduino Mega
