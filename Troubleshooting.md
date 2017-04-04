**Scanner Not Recognizing your Fingers?**

There have been issues trying to enroll with the Arduino example code. This is usually due to fingers being dry and not having good contact on the scanner. The timing of your finger on the scanner is a little tricky too. I had to try enrolling a few times before it was able to enroll or identify my finger. This is common with any fingerprint scanner like the one that is on my smartphone. Try re-enrolling your finger.

If you see this error in the SDK demo software, you probably did not place your finger on the fingerprint scanner sufficiently for each enrollment or did not have good contact:

    The enrollment is failed!

Try placing your finger exactly the same for all three enrollments and ensure that your finger has good contact against the scanner.

**Hardware Connections**

Also, make sure that there are no loose connections. The last thing to check is the connection between your scanner and Arduino. Each of the fingerprint scanners use the same command protocols so the Arduino example code in the Instructables tutorial can be used for any of the scanners.