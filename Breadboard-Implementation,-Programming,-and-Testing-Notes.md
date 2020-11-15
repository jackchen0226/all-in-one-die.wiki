# Implementation

Following Nicole's diagram of a [breadboard prototype](https://github.com/jackchen0226/all-in-one-die/issues/7), Jack's breadboard prototype was fully wired and ready for testing.

## Breadboard schematics and prototypes
### Nicole's breadboard schematic
![Nicole's breadboard schematic, contains SSD1306 OLED display](https://user-images.githubusercontent.com/72576094/97614229-eb852780-19d6-11eb-8822-8443e6a75471.png)

### Jack's converted breadboard prototype
The primary difference is that an Adafruit HUZZAH32, ESP32 feather was used in place of an Arduino Uno due to availability. This causes the several changes to pins being used, additional hardware overhead for an I2C interface with 1K ohm pullup resistors, and 3.3V logic instead of 5V. Note that while currently the SSD1306 OLED display is using an I2C interface, this may be changed to a SPI interface on a [different component in the future.](https://www.amazon.com/gp/product/B01N1LZQA8). 


![Jack's breadboard prototype, v2. now with 1000000% more accelerometer and buzzer.](https://media.discordapp.net/attachments/758774692181442581/777365374467440690/20201114_185110.jpg?width=960&height=413)

### Implementation changes and reasoning

This table summarizes the main pinout changes from the schematic to real-world implementation. The pins selected for the `Accel. CS` and `Buzzer` were arbitrarily chosen based on jumper wire length.:
| Name           | Schematic Pin | Implementation Pin | ESP32 Digital Pin |
|----------------|---------------|--------------------|-------------------|
| Potentiometer  | A0            | A0                 | A0                |
| LCD SDA        | A4            | SDA                | 23                |
| LCD SCL        | A5            | SCL                | 22                |
| Buzzer         | 7             | 15                 | 15                |
| Accel. CS      | 10            | 32                 | 32                |
| Accel. SCL/SCK | 13            | SCK                | 5                 |
| Accel. SDA/SI  | 11            | MOSI               | 18                |
| Accel. SDO/SO  | 12            | MISO               | 19                |


The `LCD SDA and SCL` connected to the I2C interface require somewhere on the bus to have external pullups because the ESP32 does not have internal pullups. Two 1K ohm resistor pullups on the SCL and SDA used to accomplish this. However if more I2C devices were placed on the bus and/or if the I2C bus operates at a faster clock, then we may need to increase the resistance of each pullup as the account for the additional capacitive load<sup>[1]</sup>.

Additionally, all of the used devices (Adafruit LIS3DH accelerometer and SSD1306) both can support either 3.3V or 5V logic, so the change in supply voltage that the ESP32 uses compared to the Uno does not need to be worried about.


## Component Testing Notes
Before compiling and uploading the code that Nicole has written, each component were individually tested. This was accomplished from following several online tutorials as well as writing individual test cases.

* SSD1306 OLED display https://randomnerdtutorials.com/guide-for-oled-display-with-arduino/
* I2C address identification https://raw.githubusercontent.com/RuiSantosdotme/Random-Nerd-Tutorials/master/Projects/LCD_I2C/I2C_Scanner.ino
* LIS3DH accelerometer https://learn.adafruit.com/adafruit-lis3dh-triple-axis-accelerometer-breakout/arduino


***
[1] H. Doug, *Microprocessor System Design - Hardware, Programming, and Interfacing*, 2020