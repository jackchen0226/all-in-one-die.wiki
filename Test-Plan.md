Current Revision 2020-12-07 (v2.0)

# Table of Contents
1. [Introduction](#intro1)
	1. [Objectives](#obj1)
2. [Reference Documents](#ref2)
    1. [Design Documentation](#designref2)
    2. [Other Documentation](#otherref2)
3. [Test Preparation](#prep3)
	1. [Equipment](#equip3)
	2. [Setup](#setup3)
4. [Unit Tests](#unit4)
5. [Integration Tests](#integrate5)
6. [Functional Tests](#function6)



## Introduction <a name="intro1"></a>
The all-in-one-gaming-die is a device that is able to sense motion via an accelerometer and in response roll a digital die; the results are displayed on a LCD. Switching between different die values is achieved with a potentiometer and in the case of a 1 plays a negative tone. 

### Objectives <a name="obj1"></a>
This document is a comprehensive list of tests cases, the plans needed to execute the test cases, and the equipment and personnel to run the test plans. The objective is to have all unit tests pass for each sensor and actuator (accelerometer, potentiometer, OLED screen, buzzer), integration tests to connect these modules together, and functionality tests to ensure the system produces random rolls. Some tests cases of import have more in-depth test plans. Templates of these test plans can be seen in `tests/`. 

https://github.com/jackchen0226/all-in-one-die/tree/main/tests 

## Reference Documents <a name="ref2"></a>
### Design Documentation <a name="designref2"></a>
* [Product Design Specification 2020-11-07 (v3.1)](https://github.com/jackchen0226/all-in-one-die/wiki/Project-Design-Specification)
* [Drafts of Layouts and Schematics Rev. 2020-12-07 (v3.0)](https://github.com/jackchen0226/all-in-one-die/wiki/Drafts-of-Layouts-and-Schematics)
* [Bill of Materials 2020-11-17 (v5.0)](https://github.com/jackchen0226/all-in-one-die/wiki/Bill-of-Materials)

### Other Documentation <a name="otherref2"></a>
* “Burning the ATMega328p Bootloader.” *Circuito.io Blog*, 4 September 2018. https://www.circuito.io/blog/atmega328p-bootloader/.
* “Adafruit LIS3DH Triple-Axis Accelerometer Breakout.” *Adafruit*, https://learn.adafruit.com/adafruit-lis3dh-triple-axis-accelerometer-breakout/arduino.
* "AN3308 Application Note." *STMicroelectronics*, June 2017. Rev 3. https://www.st.com/resource/en/application_note/cd00290365-lis3dh-mems-digital-output-motion-sensor-ultralowpower-highperformance-3axis-nano-accelerometer-stmicroelectronics.pdf

## Test Preparation <a name="prep3"></a>
Personnel requirements require at least 1 person to have a level of understanding equivalent to an Associates' degree in Computer Engineering or Computer Science and/or at least 1 person to have a level of understanding equivalent to an Associates' degree in Electrical Engineering.

Some equipment marked as optional but are not required to execute these test cases.

All tests REQUIRE an Arduino Uno or ESP32.
### Equipment <a name="equip3"></a>
* Arduino Uno or ESP32
* Voltmeter
* 6V (4 AAA batteries) and battery casing
* 4.8-5V Voltage Regulator
* 3.3V Voltage Regulator
* SSD1306 OLED display
* LIS3DH accelerometer
* Working accelerometer app on phone
* Stopwatch or timer (optional)
* 10k Ohm potentiometer
* Decibel meter (recommended to be an app on phone)

### Setup <a name="setup3"></a>
Breadboard should be set up similar to the following image and pins with the given table. The tester may use an Arduino Uno or an ESP32.

![image](https://media.discordapp.net/attachments/758774692181442581/777365374467440690/20201114_185110.jpg?width=960&height=413)


| Name           | Arduino Uno Pin | Implementation Pin | ESP32 Digital Pin |
|----------------|-----------------|--------------------|-------------------|
| Potentiometer  | A0              | A0                 | A0                |
| LCD SDA        | A4              | SDA                | 23                |
| LCD SCL        | A5              | SCL                | 22                |
| Buzzer         | 7               | 15                 | 15                |
| Accel. CS      | 10              | 32                 | 32                |
| Accel. SCL/SCK | 13              | SCK                | 5                 |
| Accel. SDA/SI  | 11              | MOSI               | 18                |
| Accel. SDO/SO  | 12              | MISO               | 19                |

In addition, ensure that the your setup contains the necessary test files pulled from the repository located in `tests/` as well as the Arduino IDE to compile and upload these files.

## 4.0, Unit Tests <a name="unit4"></a>
### 4.1, Power Test
Plug in batteries, ensure ~4.8-5V and 3.3V pins are supplying proper power. 
* Test Equipment:   
	* Voltmeter 
	* 6V(4 AAA batteries) battery case
	* 4.8-5V Regulator
	* 3.3V Regulator
* Objectives:
	* Determine what happens at low power.
	* At what percent charge of the batteries does the cube tend power off or see a degrade in performance.

### 4.2 LCD Test
The screen must show prompts for selecting values and dice roll results. 
* Test Equipment:   
	* 6V(4 AAA batteries) battery case
	* SSD1306 Display
* Objectives:
	* Confirm that all statements and prompts display correctly.
	* Placement of text is optimized for clarity.

### 4.3, Accelerometer Test
The sensor must respond to shakes with over -/+ 2g of force, other lighter motions should not elicit a response.
* Test Equipment: 
	* Accelerometer application on a cellphone.
	* LIS3DH accelerometer
	* Stopwatch (optional)
* Objectives:
	* Determine how hard the device must be shaken.
	* Get a sense for how the sensor responds to different directions.
	* Analyze how long a shake must last to register. 
	* Observe any changes to performance from intense shaking.
	* Time the length of interrupts.
	* Compare the sensor to an accelerometer on a phone. 

![image of accelerometer](https://media.discordapp.net/attachments/681360533823553639/785750454310797332/accel_test.PNG)


### 4.4, `write_out()` LCD Display Test
The `write_out(int curr_state, bool shaking, int roll)` function should display properly to the LCD display based on the inputs
* Test Equipment:
	* LCD Display
	* LIS3DH accelerometer (optional)
* Objectives:
	* LCD displays the die state properly.
	* LCD displays the shaking animation.
	* If not shaking, the LCD display shows the number rolled.



## 5.0, Integration Tests <a name="integrate5"></a>
### 5.1 Potentiometer and LCD Integration Test
The full range of motion must correspond to ranges of case values for the dice. 
* Test Equipment: 
	* 10 kOhm potentiometer
	* SSD1306 Display
* Objectives:
	* Check that the full range of motion can select the right values.
	* Get a sense for the limits of how fast or slow the pot can be used.

### 5.2, Roll of 1 Buzzer Test
The buzzer must play a tone when a 1 is rolled.
* Test Equipment:
	* Ears
	* Microphone for volume (optional)
	* Decibel meter. Can be an app on a cellphone.
	* LIS3DH Accelerometer
* Objectives:
	* Confirm that when a 1 is rolled, the buzzer plays a tone.
	* Check if any other roll values set off the buzzer.
	* Make sure that it is loud enough to hear.

### 5.3, Housing Test:
The housing must enclose the device and the setup and allow for components to be mounted into place. 
* Test Equipment:
	* 3D printed housing.
* Objectives:
	* Make sure that all components of the housing fit together well. 
	* Inspect that all parts of PCB and components are installed correctly.
	* Determine the level of stress the case can withstand. (i.e. how hard can we shake the die)

## 6.0, Functional Tests <a name="function6"></a>
### 6.1, Randomness Test
Given x number of shakes, how often does each number appear? Is the design properly seed to give more true random results?
* Test Equipment:
	* Spreadsheet to record values
* Objectives:
	* Check to see what percentage of values show up for rolling ‘n’ times.
	* Determine if values reoccur after rolling ‘n’ times, turning the device off, and rolling ‘n’ times again.

![randomness](https://media.discordapp.net/attachments/681360533823553639/785750451156811796/randomness_test.PNG)
***
### Revision History
* Version 1.1 - 12/06/2020
* Version 1.2 - 12/07/2020
* Version 2.0 - 12/07/2020. Added images