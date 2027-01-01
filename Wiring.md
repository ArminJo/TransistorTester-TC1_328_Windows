# TC1 conversion to ATmega328P

[Build and calibration](README.md#build-the-firmware) · [Board photo](pictures/Circuit.jpg) · [ATmega328P pinout, TQFP-32](https://ww1.microchip.com/downloads/aemDocuments/documents/MCU08/ProductDocuments/DataSheets/ATmega48A-PA-88A-PA-168A-PA-328-P-DS-DS40002061B.pdf#page=12)

The four links below were tested on a unit marked **T7**. Its blue PCB has a 16 MHz crystal and a five-pad P1 in the positions shown in the TC1 photos. Check each connection on your board before fitting the links.

**Unplug the battery, micro USB and programmer before soldering or checking continuity.** Empty the test socket and the K/A terminals. Remove the original MCU before fitting any links.

## Identify the pads

Look at the MCU side with the micro USB connector at the top. Rotate the [original photo](pictures/Circuit.jpg) 90 degrees counterclockwise to match the drawing. The numbers on U1 refer to the ATmega328P. U1.3 means lead 3 on U1. P1.3 means the middle pad of P1.

![Four links, ATmega328P pin numbers and resistor pads on the board tested in a T7 case](pictures/TC1-wiring.svg)

With the old MCU removed, measure from the **square** P1 pad downwards. Confirm every connection before following the drawing.

| Pad | Existing connection on this board | After conversion |
| --- | --- | --- |
| P1.1 | U1.18 | AVCC |
| P1.2 | U1.21 | GND |
| P1.3 | U1.29 | RESET |
| P1.4 | GND, U1.5 | GND |
| P1.5 | +5 V rail, U1.4 | VCC |

Check that U1.3 is unused, and that U1.7 and U1.8 go to the two ends of Y1. On the board used for this guide, U1.6 had a 10 kΩ pull-up through R23. If a pad goes elsewhere, trace that board before adding a jumper.

## Fit four links

1. Join P1.1 to P1.5 to supply AVCC.
2. Join P1.2 to P1.4 to ground U1.21. Keep P1.3 clear for RESET.
3. Check that one end of R23 goes directly to U1.6 and the other to U1.4. Bridge the two ends of R23 **or** wire U1.6 to U1.4. Leave the EN pad open. Grounding it now would short the supply.
4. Fit the ATmega328P with pin 1 at the lower right. Join U1.3 to U1.5 with a short insulated wire. Keep it clear of U1.4, which carries +5 V.

Use a meter on the actual MCU leads to check both groups. U1.3, 5 and 21 should be connected to GND. U1.4, 6 and 18 should be connected to +5 V. Check for a short between the two groups and inspect RESET for solder bridges. A continuity check at the jumper alone can miss an unsoldered lead.

## Wire an ISP header

P1 supplies only three of the six ISP signals. Take the other three from the ends of R4, R5 and R6 closest to U1. Each of these pads should have near-zero resistance to its MCU lead. A reading near 680 Ω or 470 kΩ suggests the opposite end of the resistor.

![Six-pin and ten-pin ISP headers seen from the mating side, with the six solder points](pictures/TC1-ISP.svg)

| Signal | ISP-6 | ISP-10 | Board solder point | Check at U1 |
| --- | ---: | ---: | --- | --- |
| MOSI | 4 | 1 | R4, MCU side | 15 (PB3) |
| MISO | 1 | 9 | R5, MCU side | 16 (PB4) |
| SCK | 3 | 7 | R6, MCU side | 17 (PB5) |
| RESET | 5 | 5 | P1.3 | 29 (PC6) |
| +5 V | 2 | 2 | P1.5 | 4, 6, 18 |
| GND | 6 | 10 | P1.4 | 3, 5, 21 |

Use either header. The [six-pin installation](pictures/ISPConnector.jpg) and the separate ten-pin adapter use the same six signals. On the ten-pin build only pin 10 is used for ground. Leave pins 3, 4, 6 and 8 unwired on this adapter. Confirm pin 10 reaches programmer ground. Check the ribbon cable's pin 1 mark and the [standard header views](https://ww1.microchip.com/downloads/en/appnotes/atmel-2521-avr-hardware-design-considerations_applicationnote_avr042.pdf#page=8).

**Before connecting USBasp**, check the six paths again at the exposed header pins, then check for a short between +5 V and GND. Use one 5 V source. If USBasp supplies the board, keep the battery and micro USB disconnected. Disconnect the programmer and cable before reconnecting the battery. The SPI lines are shared with the measuring circuit.
