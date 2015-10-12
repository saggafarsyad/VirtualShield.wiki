## 1. What do you need?
1. Arduino Board
2. Bluetooth Module
3. Android smartphone
4. VirtualShield toolkit

> **IMPORTANT!**  
> You'll need to set the Bluetooth module's baud rate at 115200.
> If you're using Bluetooth HC-05, you can take a look at this [tutorial](http://www.instructables.com/id/Modify-The-HC-05-Bluetooth-Module-Defaults-Using-A/)  

### Tested Hardware  
I make prototype using **Arduino Uno R3**, **Bluetooth HC-05 Module** and **Jelly Bean/Lollipop Android smartphone and tablet**. Let me know if you test on another hardware by [filling the feedback here](https://docs.google.com/forms/d/1GNHjTemEVjWcYnfhEpWde8X-b3a8A2DTP0hBY57nzf8/viewform?usp=send_form) and I will update the working list soon! 

### Toolkit Download
1. [VirtualShield app for Android] ()
2. [VirtualShield library for Arduino] ()

## 2. Installation
Install the **app** to your Android device and the **library** to Arduino IDE. [Read this guide to install library to Arduino IDE] (https://www.arduino.cc/en/Guide/Libraries)
 
## 3. Wiring
* Bluetooth TX Pin to Arduino RX Pin (pin 13)
* Bluetooth RX Pin to Arduino TX Pin (pin 12)

> **TIPS**  
> If you need to change the RX and TX Pins in Arduino:  
> 1. Go to **VirtualShield.h** in the library  
> 2. Find **#define RX_PIN**, replace the default Pin (13) with the new RX Pin  
> 3. Find **#define TX_PIN**. replace the default Pin (12) with the new TX Pin

## 4. Write Code and Compile
The library include example on how to send data using Internet Shield and using smartphone sensors with Location and Accelerometer Shield. 
On Arduino IDE, click menu **File > Examples > VirtualShield > Internet/Location/Accelerometer Shield**

## 5. Pairing Bluetooth

## 6. Setting Up Shields
### Internet Shield
Internet Shield can send data via HTTP Protocol. Set the proper **URL** to your endpoint and **HTTP Method**. GET and POST is currently supported method.

### Location Shield
Set the **Send Period** to send Location (latitude, longitude) data every certain amount of period. For example, the default value is 10000 millis (10 second), so Shield will send Location data every 10 second.

### Accelerometer Shield
Set the **Send Period** to send Accelerometer (x,y,z) data every certain amount of period. For example, the default value is 100 milliseconds, so Shield will send accelerometer data every 100 milliseconds.