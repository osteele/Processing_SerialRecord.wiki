# Recipes

## Log transmitted and received lines to the console

After an instance of `SerialRecord` has been created, call `serialRecord.log(true)`. For example:

```java
  serialRecord = new SerialRecord(this, serialPort, 2);
  serialRecord.
```

## Display the most-recently transmitted and received lines on the canvas

Display the most recently transmitted (TX) and received (RX) values on the canvas.

Note that this is already the default behavior.

```java
  serialRecord.logToCanvas();
```

## *Stop* displaying the most-recently transmitted and received lines on the canvas

The canvas display of the most-recently transmitted and received lines is helpful during initial development, but at some point you may require a canvas that contains only what you have drawn. At this time, call *any one of* the following functions.

```java
  // Prevents SerialRecord from drawing on the canvas.
  serialRecord.logToCanvas(false);
```

```java
  // Prevents SerialRecord from drawing on the canvas.
  // Log to the console, instead.
  serialRecord.logToCanvas(false);
  serialRecord.logToConsole(true);
```

```java
  // Prevents SerialRecord from drawing on the canvas.
  // Log to the console, instead.
  // This is equivalent to the previous fragment.
  serialRecord.log(true, false);
```