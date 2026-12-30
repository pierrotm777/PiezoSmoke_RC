# Software upload
This project uses an ATtiny85.  
Its bootloader must be configured for an internal 8 MHz clock.  

## How to do
To program it, several solutions exist:  
1. Use Arduino Uno as programmer with the sketch ArduinoISP.  
Wire the ATtiny85:  
• Pin 1 (RESET) → Uno pin 10  
• Pin 4 (GND)  → Uno GND  
• Pin 5 (MOSI) → Uno pin 11  
• Pin 6 (MISO) → Uno pin 12  
• Pin 7 (SCK)  → Uno pin 13  
• Pin 8 (VCC)  → Uno 5V  
`Optional: put a 10 µF capacitor between Uno RESET and GND to stop auto-reset hiccups.`

2. Use a USBAsp-type programmer.  
![](USBAsp.png).  

• by exemple (change com port by your)
  `avrdude -c avrisp -P COM3 -p t85 -b 19200 -U flash:w:firmware.hex:i`  

• into IDE Arduino.  
![](Upload_by_IDE.png).  
