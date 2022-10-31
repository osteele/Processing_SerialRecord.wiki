The SerialRecord library can be set to display transmitted and received data in the sketches display window (its *canvas*), to log it to the [Processing console](https://processing.org/reference/println_.html), or both.

## Controlling the display of transmitted data on the canvas

By default, transmitted and received data is displayed at the bottom of the canvas, respectively prefixed by `TX` and `RX`.

To disable display to canvas: Call `serialRecord.logToCanvas(false)`, where `serialRecord` is an instance of `SerialRecord` that has been created via a statement such `serialRecord = new SerialRecord(this, serialPort)` in the sketch `setup()` function.

To enable display to canvas: Call `serialRecord.logToCanvas()` or `serialRecord.logToCanvas(true)`, where `serialRecord` is an instance of `SerialRecord`.

The advantages of displaying transmitted data on the canvas, over logging it to the console, are:

- It is easier to see the *latest values* that were transmitted and received.
- If the latest message is an error message, it is displayed where you are likely to be looking.
  You don't have to open the console to see it.
- The display of these values doesn't hide console messages, by burying them in a mass of transmitted and receive logs
  and scrolling them off the visible portion of the console, as happens when these values are logged to the console.

The disadvantages are:

- You can only see the *latest* values; not a history of them.
- The information clutters the canvas.

If you are creating a visual effect on the canvas, you will at some point want to disable the SerialRecord library's use of the canvas. (See below.)

## Logging transmitted data to the console

Transmitted and received data can be automatically logged to the text console.

To enabled logging to the console: Call `serialRecord.logToConsole()` or `serialRecord.logToConsole(true)`.

To enabled logging to the console: Call `serialRecord.logToConsole(false)`.

The advantages of displaying transmitted data on the canvas, over logging it to the console, are:

- The console contains *all* sent and received data.
- The canvas presents only what your sketch draws on it; it is not cluttered with transmitted and received values.
  ("Note that the console works well for occasional messages, but is not intended for high-speed, real-time output." — [Processing Development Environment](https://processing.org/environment#processing-development-environment-pde))

The disadvantages are:

- You don't have to open the console to see messages. This is especially inconvenient for error messages.
- *Other* console messages (from your sketch, or from other libraries), are obscured by all the transmit / receive log
  lines, and may be rapidly scrolled off the visible portion of the console.

## Warning and error messages received on the serial port

When serial data is logged to the canvas, error messages that are sent from the Arduino are also displayed on the canvas.

Warning, and error messages that are received on the serial port are always displayed on the console, regardless of whether logging of SerialRecord transmissions is enabled.

A warning or error message is a message that begins with `"Warning:"` or `"Error:"`.
The [SerialRecord library for Arduino] transmits messages in this format when it detects certain errors, such as when the Arduino receives a record with an unexpected number of values, or a malformed line.
You can also add your own code to the Arduino sketch, e.g. `Serial.println("Error: the motor did not respond")`, in order to send messages that are automatically displayed on the

[SerialRecord library for Arduino]: https://osteele.github.io/Arduino_SerialRecord/

## What is logged

Only data that is sent via the `SerialRecord.send()`, `SerialRecord.receive()`, and their synonyms `SerialRecord.read()` and `SerialRecord.write()`, are logged.
Data that is transmitted via the underlying `Serial` instances's methods is not logged.
For example, in the following code fragment, `40,2` will be logged; `Oh no, not again` will not be.

```java
  serialRecord.values[0] = 40;
  serialRecord.values[1] = 2;
  serialRecord.send();

  serial.println("Oh no, not again");
```
