## 1. What do you need?
1. Arduino Board
2. Bluetooth Module
3. Android smartphone
4. VirtualShield toolkit

> **IMPORTANT!**  
> You'll need to set the Bluetooth module's baud rate at 115200.
> If you're using Bluetooth HC-05, you can take a look at [this tutorial](http://www.instructables.com/id/Modify-The-HC-05-Bluetooth-Module-Defaults-Using-A/)  

### Tested Hardware  
I make prototype using **Arduino Uno R3**, **Bluetooth HC-05 Module** and **Jelly Bean/Lollipop Android smartphone and tablet**. Go to [Tested Hardware page](https://github.com/saggafarsyad/VirtualShield/wiki/Tested-Devices) to see more.

## 2. Installation
a. Download the [**app**](/), and install the apk to your Android device
b. Clone this [**repo**]() or download this [**file**], extract to **Arduino's library folder** (the default folder is in Documents/Arduino/libraries). For complete guide, [read this tutorial](https://www.arduino.cc/en/Guide/Libraries)
 
## 3. Wiring
a. Bluetooth TX Pin to Arduino RX Pin (pin 13)
b. Bluetooth RX Pin to Arduino TX Pin (pin 12)

> **TIPS**  
> If you need to change the RX and TX Pins in Arduino:  
> 1. Go to **VirtualShield.h** in the VirtualShield library folder
> 2. Find **#define RX_PIN**, replace the default Pin (13) with the new RX Pin  
> 3. Find **#define TX_PIN**. replace the default Pin (12) with the new TX Pin

## 4. Write Code and Compile
The library include example on how to send data using Internet Shield and using smartphone sensors with Location and Accelerometer Shield. 
On Arduino IDE, click menu **File > Examples > VirtualShield > Internet/Location/Accelerometer Shield**

## 5. Pairing Bluetooth
a. Click the **Bluetooth icon** on the top-right corner
b. Click an item from **Paired Devices** list or click **Scan for Devices** to search for the Bluetooth module if it is not paired yet. When Android asked for a PIN, enter the right PIN to pair. In most case, Bluetooth module default PIN is **1234**.

## 6. Setting Up Shields
### Internet Shield
Internet Shield can send data via HTTP Protocol. Set the **URL** to your endpoint and **HTTP Method**. GET and POST is currently supported method.

### Location Shield
Set the **Send Period** to send Location (latitude, longitude) data every certain amount of period. For example, the default value is 10000 millis (10 second), so Shield will send Location data every 10 second.

### Accelerometer Shield
Set the **Send Period** to send Accelerometer (x,y,z) data every certain amount of period. For example, the default value is 100 milliseconds, so Shield will send accelerometer data every 100 milliseconds.

## 7. Start the Shield