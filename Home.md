# Basic Chip/Peripheral Interfacing

In the contents of this repository you will find the C files and supporting script to compile and display a message on a MAX7219 controlled led matrix using an Aarduino Uno or a bare atmega328p

## Wiring of the Arduino/atmega328p

### If using an Arduino Uno
The 5 output pins of the MAX729 that need to be wired to the arduino are VCC, GND, DIN, CS, and CLK. VCC should be wired to the +5V pin of the arudino uno, GND should be wired to any of the GND pins of the arduino uno, CLK should be wired to PIN 13, DIN should be wired to PIN 11, CS should be wired to PIN 10, and CLK should be wired to PIN 13.

<blockquote class="imgur-embed-pub" lang="en" data-id="a/nZ4wjbR"  ><a href="//imgur.com/a/nZ4wjbR">Arduino Wiring Diagram</a></blockquote>


### If using a bare atmega328p
Here the VCC pin should be tied to the same +5V source as the atmega, GND should be on the common ground with the atmega as well. CLK should be wired to pin 19 (PB5), CS should be wired to pin 16 (PB2), DIN should be wired to pin 17 (PB3).

<blockquote class="imgur-embed-pub" lang="en" data-id="a/ZKvkVLb"  ><a href="//imgur.com/a/ZKvkVLb">Atmega Wiring</a></blockquote>


## To Display A Custom Message

Edit max719.h line 109 and you will find the string that sends the message to be displayed on the matrix

## Video Demo
[Youtube Video Demo](https://youtu.be/NTnh9v--L80)

