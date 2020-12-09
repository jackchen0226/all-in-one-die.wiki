# Implementation

Following Nicole's diagram of a [breadboard prototype](https://github.com/jackchen0226/all-in-one-die/issues/7), Jack's breadboard prototype was fully wired and ready for testing.

## Breadboard schematics and prototypes
### Nicole's breadboard schematic
![Nicole's breadboard schematic, contains SSD1306 OLED display](https://user-images.githubusercontent.com/72576094/97614229-eb852780-19d6-11eb-8822-8443e6a75471.png)

### Jack's converted breadboard prototype
The primary difference is that an Adafruit HUZZAH32, ESP32 feather was used in place of an Arduino Uno due to availability. This causes the several changes to pins being used, additional hardware overhead for an I2C interface with 1K ohm pullup resistors, and 3.3V logic instead of 5V. Note that while currently the SSD1306 OLED display is using an I2C interface, this may be changed to a SPI interface on a [different component in the future.](https://www.amazon.com/gp/product/B01N1LZQA8). 


![Jack's breadboard prototype, v2. now with 1000000% more accelerometer and buzzer.](https://media.discordapp.net/attachments/758774692181442581/777365374467440690/20201114_185110.jpg?width=960&height=413)

### Implementation changes and reasoning

This table summarizes the main pinout changes from the schematic to real-world implementation. The pins selected for the `Accel. CS` and `Buzzer` were arbitrarily chosen based on jumper wire length.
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

1. SSD1306 OLED display https://randomnerdtutorials.com/guide-for-oled-display-with-arduino/
2. I2C address identification https://raw.githubusercontent.com/RuiSantosdotme/Random-Nerd-Tutorials/master/Projects/LCD_I2C/I2C_Scanner.ino
3. LIS3DH accelerometer https://learn.adafruit.com/adafruit-lis3dh-triple-axis-accelerometer-breakout/arduino
4. SSD1306 SPI, note on DC https://community.particle.io/t/ssd1306-via-hardware-spi/8448
5. Adafruit SSD1306 library https://github.com/adafruit/Adafruit_SSD1306
6. Adafruit LIS3DH accelerometer library https://learn.adafruit.com/adafruit-lis3dh-triple-axis-accelerometer-breakout/arduino


### SSD1306 OLED Display
In development, 2 versions of this display will be used. In the PCB, connections for a 5 pin SPI based display were implemented, and during prototyping a 2 wire I2C based display. Thankfully the Adafruit_SSD1306 library can easily support both types of interfacing through the creation of the `display` class.

```
// I2C interfacing
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);
// SPI interfacing
Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT,
  OLED_MOSI, OLED_CLK, OLED_DC, OLED_RESET, OLED_CS);
```

For setup, the display needs to do the following. Note that the I2C address **MUST** be hard coded onto the program, code for which can be found on Component Testing Note 1.
```
void setup() {
	//initialize display at specified I2C address
	if(!display.begin(SSD1306_SWITCHCAPVCC, 0x3D)))
	{
		//loop forever and send a visible error signal
	}

	//show initial display buffer to clear it
	display.display()
	//wait 2 seconds
	delay(2000)

	//clear buffer
	display.clearDisplay()
}
```

To display something, you'd write to the buffer then display it out. Some boilerplate is also needed for specifically writing test and can be easily seen from the function `testdrawchar()` in any example in the Component Testing Note 5.

```
void testdrawchar(void) {
  display.clearDisplay();

  // Text boilerplate
  display.setTextSize(1);      // Normal 1:1 pixel scale
  display.setTextColor(SSD1306_WHITE); // Draw white text
  display.setCursor(0, 0);     // Start at top-left corner
  display.cp437(true);         // Use full 256 char 'Code Page 437' font
                               // Unsure if other fonts exist

  // Not all the characters will fit on the display. This is normal.
  // Library will draw what it can and the rest will be clipped.
  for(int16_t i=0; i<256; i++) {
    if(i == '\n') display.write(' ');
    else          display.write(i);
  }

  display.display();
  delay(2000);
}
```

Because we'd want to display the current die state, as well as the results of the roll, in simple text format, it would be advantageous to write a function which takes these as inputs and displays them out. This function would display the current die state no matter what, and either the completed roll or something fancy when the die is currently being shook.

```
void write_out(int curr_state, bool shaking, int roll)
{
	// clear display
	// text boilerplate


	switch (curr_state) {
		case 4:
			// Display 'current die: d4'
			break;
		case 6:
			// Display 'current die: d6'
			break;
		...
		default:
			// Display 'unknown state' or 'current die: d20'
	}
	if (shaking) {
		// Display shaking
	}
	else if (roll) {
		// Display out roll
	}
	else
		// Display nothing

	display.display();	// Display characters

}
```
IMPORTANT TO NOTE: the size of each character in the standard font is 8 pixels tall, 6 pixels wide. On a 128 x 64 display, this allows 21 x 8 characters.


To use this function, you'd enter something like the following:

`write_out(4, false, 2);	// In d4 mode, currently not shaking, a roll of 2 was obtained`

`write_out(6, false, 3);	// In d6 mode, currently not shaking, a roll of 3 was obtained`

`write_out(10, true, 0); // In d10 mode, currently shaking`

`write_out(10, true, 9); // In d10 mode, currently shaking`


Die mode as well as obtained roll would be obtained and calculated in `loop()` but outside of `write_out()`.
***

### Accelerometer

TODO: flesh out section

The LIS3DH accelerometer is wired using a SPI interface. Just like the SSD1306 display, the LIS3DH has an Adafruit library to interface with it. Using a software SPI, we use the accelerometer CS, SCL, SDA, and SDO. In the code, they are represented as LIS3DH_CS, LIS3DH_CLK, LIS3DH_MOSI, LIS3DH_MISO respectively. To set it up, we'd first need boilerplate to begin the interface on an address. 

For our application, we also need to set up an "interrupt" after a specified G-force is detected, specify a data sampling rate on the chip itself, and then determine the duration of the and intensity of the G-force to generate the interrupt as well as how long the interrupt is sustained high.

```
Adafruit_LIS3DH lis = Adafruit_LIS3DH(LIS3DH_CS, LIS3DH_MOSI, LIS3DH_MISO, LIS3DH_CLK);		// Instantiate accelerometer

void setup() {
	if (! lis.begin(0x18)) {	// An address, Component Testing Note 3 mentions this can be 0x19 for alt. i2c addr.
		// Couldn't start
		while(1) yield();
	}

	lis.setRange(LIS2DH_RANGE_2_G);		// Specified G-force can be 2, 4, 8, or 16

	lis.setDataRate(LIS3DH_DATARATE_25_HZ);		// Datarate iused for sampling and timing. Can be 1, 10, 25, 50, 100, 200, 400 Hz

	lis.setClick(1, CLICK_THRESHOLD, CLICKLIMIT, CLICKLATENCY, CLICKWINDOW);	// Single click interrupt.
}
```

After setup, you can use `lis.getClick()` to set an interrupt on the specified G-force. For the inputs during setup in `setClick()`, the value CLICKLIMIT determines the duration of acceleration is maintained before click is generated, and the value CLICKLATENCY determines the duration that the interrupt or click is maintained high before set back to low. CLICKWINDOW determines the duration after an interrupt is set back to low before another latency windows can be detected and another interrupt generated. CLICK_THRESHOLD is essentially a magic number where higher is more useful for lower G-forces, we'll be using CLICKWINDOW=125 from Nicole's testing.

All of these timing values are determined based on the specified data rate. To get the time in seconds, divide the values by the datarate in Hz. The values to be used is CLICKLIMT=13, and a CLICKLATENCY=50 to get 0.5s and 2s respectively. Therefore one would need to shake for at least 0.5s to detect shaking, and the shaking animation would play for 2s.

To get a click, one can either read an interrupt pin, or run `lis.getClick()`. For our case, because the interrupt pin is not used in the PCB, we would implement using the getClick method.

While we could hook the click detection just to the display, we also want to make sure the shaking lingers for a bit. This occurs when the click transitions from 1 -> 0, this means when a click was NOT detected and the previous click WAS detected, then we need to make sure that the die result lingers for a bit.

```
uint8_t click = 0;
click = lis.getClick();

if (!(click & 0x30)) {			// click definitely not generated when bit 4 or 5 are not set
								// obtained from tapdemo example
	// no click occurred now

}
else if (click & 0x10) {		// click generated when when bit 4 is set
	// click occurred, currently rolling
}

if (/*previous click and currently no click*/) {		// Determine transition from 1 -> 0
	// display roll and wait for some time
}

```
***

### Buzzer

On a normal Arduino, a piezo buzzer can easily be used using the `tone()` function and passing in the GPIO pin number, the integer frequency to play at, and (optionally) the duration. `noTone()` is used to stop the tone from being played.
```
	tone(GPIO_PIN, FREQUENCY);
	tone(GPIO_PIN, FREQUENCY, DURATION);

	// examples
	tone(15, 147);			// On pin 15, play at a tone of 147 Hz
	tone(15, 440, 1000);	// On pin 15, play at a tone of 440 Hz for 1000 ms

	noTone(15);				// Stop pin 15 from playing a tone
```

However the ESP32 does not have the tone functions implemented within its library. Thankfully the piezo buzzer generates a sound based off of a pulse width modulation (PWM) signal in which the GPIO pin rapidly changes from 0 to 1 at a specified frequency and duty cycle. Many devices work off of PWM signals, LEDs adjust their luminescence, buzzers plays sounds at the specified frequency. 

For the case of an ESP32, a PWM signal can be controlled on a GPIO pin by setting up a digital channel and mapping it to a GPIO. Then the user can modify the frequency and duty cycle of the PWM signal on the digital channel which directly affects the GPIO pin. The syntax works like a following:

```
#define BUZZER_PIN 	15		// Buzzer pin
#define BUZZER_FREQ	2000	// Initial PWM frequency
#define BUZZER_CH	0		// Digital channel to be mapped to a buzzer
#define RES 		8		// Resolution of the channel for duty cycle

void setup() {
	// Configure the digital buzzer
	ledcSetup(BUZZER_CH, BUZZER_FREQ, RES);
	// Attach channel to physical pin
	ledcAttachPin(BUZZER_PIN, BUZZER_CH);

	// Manually set the duty cycle of the PWM to 50% (half of the max of 2^RES)
	ledcWrite(BUZZER_CH, 125);

	// Play a tone on the digital channel for 63 ms then stop for 63 ms
	ledcWriteTone(BUZZER_CH, 147);
	delay(63);
	ledcWriteTone(BUZZER_CH, LOW);
	delay(63);
	// Play another and stop
	ledcWriteTone(BUZZER_CH, 440);
	delay(63);
	ledcWriteTone(BUZZER_CH, LOW);
	delay(63);
}
```

Since the pattern played is hard set, we can run a simple function that contains both the general arduino code. To maintain capability for compilation on ESP32, we could comment out the function using `tone()` and un-comment out the function using `ledcWriteTone()`

```
// Comment if an ESP32 is used
void play_sound() {
	// pattern using tone() and noTone()
}

void play_sound_esp32() {
	// pattern using ledcWriteTone()
}
```

The pattern to be played is a 1/4 measure on a 120 bpm, 4/4 signature song. Note that these frequencies can be doubled or halved to increase or decrease an octave.
| Actual Freq. [Hz] | Rounded Freq. [Hz] | Duration [ms] |
|-------------------|--------------------|---------------|
| 146.83            | 147                | 63            |
| OFF               | OFF                | 63            |
| 146.83            | 147                | 63            |
| OFF               | OFF                | 63            |
| 293.66            | 294                | 125           |
| OFF               | OFF                | 125           |
| 220.00            | 220                | 250           |
| OFF               | OFF                | N/A           |

## Full Implementation Notes

[1] H. Doug, *Microprocessor System Design - Hardware, Programming, and Interfacing*, 2020