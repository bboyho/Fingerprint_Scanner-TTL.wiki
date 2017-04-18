# FPS Experiments

Underneath the enclosure, the scanner uses 8 blue LEDs and tiny camera to read a fingerprint. On the back, there is a processor that will try to read whatever is placed on top of the scanner's enclosure. Here is an image that shows the fingerprint scanner that was carefully opened:

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GT-511C1ROpenedTopView.jpg" title="GT-511C1R Opened" width="30%"></div>

### Hand Drawn "Fingerprint"

I was interested in seeing if the fingerprint scanner was able to identify any other items placed on the fingerprint scanner. I tested using a few drawings on a sticky note:

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/FingerprintScribbleDrawing.jpg" title="Hand Drawn Fingerprint (i.e. Scribbles) w/ Fiducials"width="50%"></div>

I drew fiducials to align the fingerprint scanner's with the drawing in the image shown below. This ensured that the fingerprint was placed in the same position for each scan.

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/FingerprintScribbleScan.jpg" title="Scanning the Hand Drawn Fingerprint"></div>

I first drew a pattern in test#1 and test#2 . Test#1 failed to enroll properly since it was not unique. Test#2 was successful in enrolling and identifying. I continued to test the drawing in test#1 to see when the scanner would accept the drawing. In test#3, I drew a bit more but the fingerprint scanner was unable to recognize the drawing. The drawing in test#4 was enough for the scanner to recognize by adding lines and scribbles similar to the unique patterns of a person's fingerprint. In test#5, I was interested in seeing if the scanner was able to recognize words as a fingerprint. While the fingerprint scanner was able to recognize that there was a "finger" pressed on the scanner, it failed to complete the enrollment process. The words probably did not create enough of a pattern for the scanner to accept. 

I was also interested in how each of the images would look like when it was scanned. Luckily, the _SDK_Demo.exe_ had a feature to get the image and save as a bitmap. The "Get Image" button requires the a valid fingerprint press before it begins scanning. The Get Raw Image immediately scans whatever is on the scanner even if it is not a valid fingerprint pattern. After clicking on the "Save Image To File", a 240x216 sized bitmap image was saved to my computer.

<table class="table table-hover table-striped table-bordered">
<tr><th>Test#1</th><th>Test#2</th><th>Test3</th><th>Test#4</th><th>Test#5</th></tr>
<tr><td><div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GetRawImageTest1.bmp" title="GetRawImageTest1.bmp"></div></td><td><div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GetRawImageTest2.bmp" title="GetRawImageTest1.bmp"></div></td><td><div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GetRawImageTest3.bmp" title="GetRawImageTest3.bmp"></div></td><td><div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GetRawImageTest4.bmp" title="GetRawImageTest4.bmp"></div></td><td><div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GetRawImageTest5.bmp" title="GetRawImageTest5.bmp"></div></td></tr></table>

### More Failed Attempts

a SparkFun board, and the palm of my hand.

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GetImageSparkFun.bmp" title="SparkFun EL Sequencer Silskcreen"></div>

palm... lower probability recognize
# FPS Experiments

Underneath the enclosure, the scanner uses 8 blue LEDs and tiny camera to read a fingerprint. On the back, there is a processor that will try to read whatever is placed on top of the scanner's enclosure. Here is an image that shows the fingerprint scanner that was carefully opened:

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GT-511C1ROpenedTopView.jpg" title="GT-511C1R Opened" width="30%"></div>

### Hand Drawn "Fingerprint"

I was interested in seeing if the fingerprint scanner was able to identify any other items placed on the fingerprint scanner. I tested using a few drawings on a sticky note:

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/FingerprintScribbleDrawing.jpg" title="Hand Drawn Fingerprint (i.e. Scribbles) w/ Fiducials"width="50%"></div>

I drew fiducials to align the fingerprint scanner's with the drawing in the image shown below. This ensured that the fingerprint was placed in the same position for each scan.

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/FingerprintScribbleScan.jpg" title="Scanning the Hand Drawn Fingerprint"></div>

I first drew a pattern in test#1 and test#2 . Test#1 failed to enroll properly since it was not unique. Test#2 was successful in enrolling and identifying. I continued to test the drawing in test#1 to see when the scanner would accept the drawing. In test#3, I drew a bit more but the fingerprint scanner was unable to recognize the drawing. The drawing in test#4 was enough for the scanner to recognize by adding lines and scribbles similar to the unique patterns of a person's fingerprint. In test#5, I was interested in seeing if the scanner was able to recognize words as a fingerprint. While the fingerprint scanner was able to recognize that there was a "finger" pressed on the scanner, it failed to complete the enrollment process. The words probably did not create enough of a pattern for the scanner to accept. 

I was also interested in how each of the images would look like after it was scanned. Luckily, the _SDK_Demo.exe_ had a feature to get the image and save as a bitmap. The "Get Image" button requires a valid fingerprint press before the device begins scanning. The "Get Raw Image" immediately scans whatever is on the scanner even if it is not a valid fingerprint pattern. After clicking on the "Save Image To File", a 240x216 sized bitmap image was saved to my computer. Below are images of the tests after saving the patterns:


<table class="table table-hover table-striped table-bordered">
<tr><th>Test#1</th><th>Test#2</th><th>Test3</th><th>Test#4</th><th>Test#5</th></tr>
<tr><td><div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GetRawImageTest1.bmp" title="GetRawImageTest1.bmp"></div></td><td><div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GetRawImageTest2.bmp" title="GetRawImageTest1.bmp"></div></td><td><div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GetRawImageTest3.bmp" title="GetRawImageTest3.bmp"></div></td><td><div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GetRawImageTest4.bmp" title="GetRawImageTest4.bmp"></div></td><td><div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GetRawImageTest5.bmp" title="GetRawImageTest5.bmp"></div></td></tr></table>

### More Failed Attempts

I tried using the silkscreen and traces of the SparkFun EL Sequencer to see if the scanner was able to enroll. Unfortunately, it was not able to accept the board as a fingerprint. The board seem to be too far away causing the image to be dimly lit and the silkscreen was not sufficient enough to pass as a pattern. Below is an image taken of one of the SparkFun EL Sequencer's silkscreen that failed to enroll:

<div align="center"><img src="https://raw.githubusercontent.com/bboyho/Fingerprint_Scanner-TTL/master/Documentation/GetRawImageSparkFun.bmp" title="SparkFun EL Sequencer Silkscreen"></div>

As a final test, scanner was used with the palm of a hand. While it was able to enroll once, the scanner was not able to recognize it a majority of the time. It was not easy to place the fingerprint scanner on the same location of the palm. The scanner was only able to recognize the palm once. It's possible that the ridges on the palm of a hand and the amount of pressure that was placed on the scanner was not sufficient to enough.