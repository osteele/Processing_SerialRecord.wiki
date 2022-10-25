## "UnsatisfiedLinkError: Could not load the jssc library: Couldn't load library library jssc"

**Symptom**: When you run the sketch, a red error message is displayed at the bottom of the sketch window: "UnsatisfiedLinkError: Could not load the jssc library: Couldn't load library library jssc"

<img width="691" alt="couldnt-load-jssc" src="https://user-images.githubusercontent.com/674/197658849-9368c8b5-fece-4911-b94d-ab20ef6a22de.png">

**Explanation**: If you are running Processing 4.0.1 on an Apple Silicon computer, this is an expected error.
It is a bug in the Processing IDE. The bug affects any sketch that uses the serial port; it is not specific to the SerialRecord library.

**Solution**: See [this page](https://notes.osteele.com/courses/interaction-lab/using-serial-with-processing-4-on-apple-silicon) for step-by-step instructions on how to solve the problem.

## Display window is gray; error message is shown in the sketch window

<img width="1196" alt="error-opening-serial-port" src="https://user-images.githubusercontent.com/674/197658117-4a85f296-e405-4fb0-819b-2bd60cf2fa15.png">

**Explanation**: This is probably because the sketch couldn't detect which serial port is connected to the Arduino.

**Next steps**:

In order to verify this, you need to see the rest of the messages that are displayed in the console.

1. Click the icon that looks like a horizontal line with an arrow pointing up, at the lower right of the console. (In this screenshot, the icon has an arrow pointing *down*, because the console has been opened. If the arrow already points down, you should *not* click it again.)
2. Drag upwards anywhere on the red bar, in order to increase the amount of the window that is allocated to the console.
   (You may also wish to drag the entire window to a larger height, so that there is more total room for the combined height of the sketch source code and the console.)

![console-affordances](https://user-images.githubusercontent.com/674/197658351-30f37004-4d4d-482b-a904-d3cf255a6316.png)

Now, verify that the text displayed in the console is (approximately) as shown in the screenshot in the following section, and if it is, proceed with the instructions in that section.

## Console message: "RuntimeException: Error opening serial port null: Null not permitted"

<img width="770" alt="serial-port-not-found" src="https://user-images.githubusercontent.com/674/197658387-197fec64-7862-4457-bec4-942a6fbd8bef.png">

**Explanation**: The examples use the [`SerialUtils.findArduinoPort()`][findArduinoPort] function to discover which serial port is connected to the Arduino. If an Arduino is connected to the computer, and this function is unable to discover it, the console at the bottom of the Processing sketch window will print a list of serial ports, ending with by the text:

> `See https://github.com/osteele/Processing_SerialRecord/wiki/Find-the-Arduino-Serial-Port for information on how to identify the appropriate serial port.`

**Solution**: Follow the link in that message,
<https://github.com/osteele/Processing_SerialRecord/wiki/Find-the-Arduino-Serial-Port>,
for instructions as to how to modify the sketch.

[findArduinoPort]: https://github.com/osteele/Processing_SerialRecord/wiki/Find-the-Arduino-Serial-Port