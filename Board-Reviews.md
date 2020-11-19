Team3: Jack Chen, Nicole Fellows, Devon Mickels, Hannah Mortimer \
ECE 411\
Peer Board Review\
11/18/20 \
Ver. 1.2 

## Board Review 1 with Andrew Greenberg Nov. 14, 2020
While the board review with Andrew does not count for graded credit, it was deemed important for documenting board reviews since the second review with Team 13 occurred after updates that were made per Andrews advice. Meeting began with a brief overview of how the device works, what are the sensors, actuators, and processor:
- The sensors are a potentiometer to select the die value, and the accelerometer to sense when the device is shaken. The actuators are the display to show prompts and results, and the buzzer to respond when a 1 is rolled. The processor is the ATMega328p.
In the following sections, the review focused first on the schematic of the layout and then moved onto the board design. Each part of the board review is broken into what was being analyzed. 
### Block Diagram:
- Discussed the particular accelerometer used in the device, the LIS3DH. Positive feedback on setting the sensitivity high enough to reduce the chance of incorrectly initiated rolls.
- Went over the use of the potentiometer to select dice values and to decide whether or not to roll the same value again.

## Schematic:
### Power:
- There are 2 parts, the dc femail to take in power with 5V regulator, power led to show that power is working correctly, added 3.3V regulator for the accelerometer.
- Use of the linear regulator seen as a solid decision to save on power usage.
- Noticed on the 5V regulator that IC1 is not set to a value. Will need to set one
- Do not connect Vout on 3.3V to the 5V regulator.

### USB to Serial:
- Good job on shield for capacitor to ground.
- Rx goes to Rx, Tx goes to Tx, that is wrong. Need to double check inputs and outputs and correct those connections.

### Crystal Resonator:
- Looks fine, good use of capacitors.
### OLED Display:
- Double check voltage being used for screen.
### Buzzer:
- Make sure to put a 0 Ohm resistor on buzzer so it does not mess up trying to program processor.
### Accelerometer:
- Pins 10 and 11 are not being used. Might be a good idea to use them as test points.
- Probably do not want to ground chip select. In SPI mode, it needs to go to output for the chip select. Need to not ground since SPI requires CS to go from high to low to start using SPI mode. 
### General Remarks:
- Need to add 100nF bypass capacitors wherever there is Vdd.
- Any single chip that is off in space need local charge reservoirs.
- After running ERC: interrupt pins can go to test points if wanted. Std power warnings team can approve.
- Overall, good looking schematic.
## Board Layout:
- Ground plane is on both sides. Good.
- Need to change dimensions to different layer, they are currently copper, won't work with OSHpark.
- Power traces are nice and thick.
- Need to update team name to follow instructions for OSHpark ordering.
- USB connector is type b and fairly large but not a problem overall.
- Need to staple board. Ground vias needed every 1/2 inch. The more the better.

## Board Review 2 with Team 13 Nov. 15, 2020
Team 13 is comprised of Jennifer Jordan, Seth Rohrbach, Tiffani Shilts, and Katie Loseke. \
The meeting began by going over a brief explanation of how the device works and the overall goal of the design. The review first went over the schematic and then the board design which are broken into sections below.
## Schematic:
### Power:
- Looked over datasheet for 5V voltage regulator.
- Discussed why there was the need for a 5V and 3.3V regulator. The 3.3V regulator is necessary for the accelerometer. Everything else runs off the 5V.
- Team 13 confirmed that SMD components were used for the capacitors. Their team has had issues with sourcing those components. Make sure the caps are rated twice the needed input for voltage regulation.
### USB to Serial:
- Team 13 stressed the importance of breadboarding this portion of the circuit.
### ATMega318p:
- Good thing there are bypass capacitors.
### OLED Display:
- Need to check how much current the screen pulls. Screen tends to be a hungry current component.
### General Comments:
- Team 13 encouraged the addition of more test points.
## Board Layout:
- Make sure connectors have been sourced properly. The parts have been sourced on Mouser, the BOM is ready to go.
- Make sure the plastic housing on the pins will not interfere with other housing, some connectors can be pretty thick.
- Team 13 confirmed that the proper designs rules for using EagleCAD were ready for OSHpark. They are ready, currently have the necessary layers after the review with Andrew.
- Double checked that the proper ground plate was present. 
- Team 13 did not see any right angles in the traces which is good.
- Make sue to breadboard test using a battery park. Different batteries vary in the discharge rate; might want to go with lithium batteries.
- Make sure capacitors are as close as possible to processor.

