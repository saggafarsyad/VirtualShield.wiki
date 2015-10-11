## 1. What do you need?
1. Arduino Board
2. Bluetooth Module
3. Android smartphone with VirtualShield app installed

> **IMPORTANT!**
>
> Before you get started, you'll need to set the Bluetooth module's baud rate at 115200.
> If you're using Bluetooth HC-05, you can take a look at this [tutorial](http://www.instructables.com/id/Modify-The-HC-05-Bluetooth-Module-Defaults-Using-A/)

### Tested Hardware
I test to make prototype using Arduino Uno R3, Bluetooth HC-05 Module and Jelly Bean/Lollipop Android smartphone and tablet. Let me know if you test on another hardware by [filling the feedback here (https://docs.google.com/forms/d/1GNHjTemEVjWcYnfhEpWde8X-b3a8A2DTP0hBY57nzf8/viewform?usp=send_form) and I will update the working list soon! 

## 2. Wiring
* Bluetooth TX Pin to Arduino RX Pin (pin 13)
* Bluetooth RX Pin to Arduino TX Pin (pin 12)

> **TIPS**
> 
> If you need to change the RX and TX Pins in Arduino:  
> 1. Go to **VirtualShield.h** in the library  
> 2. Find **#define RX_PIN**, replace the default Pin (13) with the new RX Pin
> 3. Find **#define TX_PIN**. replace the default Pin (12) with the new TX Pin