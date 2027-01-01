# LCR-TC1 with an ATmega328P

Build Markus Reschke’s ComponentTester firmware for a TC1 clone converted from an LGT8F328P to an **ATmega328P in TQFP-32**, with a 16 MHz crystal and a 128 × 160 ST7735 display. The latest version tested here is **1.57m (July 2026)**.

The tester used to verify 1.57m has **T7** printed on its case. Its blue board matches the TC1 photos around U1, P1, Y1 and R1–R6. The PCB revision is unknown. Verify the pad connections before converting another unit, even if it carries the same label.

**[Conversion wiring and continuity checks](Wiring.md)** · [ISP-6 and ISP-10](Wiring.md#wire-an-isp-header) · [Photos](#pictures)

![TC1 board orientation and four jumper connections](pictures/TC1-wiring.svg)

## Build the firmware

1. Download [ComponentTester-1.57m.tgz](https://github.com/kubi48/TransistorTester-source/raw/95bd8aca0e5a6fb3eb2a1d2ed0f02ec8fb65c7e2/Markus/ComponentTester-1.57m.tgz) and extract it into a fresh directory. This repository provides the TC1 configuration and build tools. The archive supplies the firmware sources.
2. Copy this repository’s `config.h`, `config_328.h` and `Makefile` into the directory containing `main.c`, replacing the originals. On Windows also copy the supplied `.cmd`, `.exe` and `.dll` files and `avrdude.conf`.
3. On Windows, check the Arduino AVR toolchain path in [SetPath.cmd](SetPath.cmd) and run `make_all.cmd`. With GNU Make and AVR GCC on Linux, run `make all` from the extracted source directory.
4. Check that both `ComponentTester.hex` (Flash) and `ComponentTester.eep` (EEPROM) were generated. Use the pair from the same build.

The configuration enables the self-test, ESR, Vloss and base-emitter capacitance display. With AVR GCC 5.4.0, 1.57m uses 32,140 bytes of Flash, 248 bytes of static RAM and 754 bytes of EEPROM. The Makefile uses the AVR GCC target `atmega328` and the AVRDUDE part `m328p` for the ATmega328P.

## Program the converted board

Follow the [wiring checks](Wiring.md) first. Leave the socket empty. If the programmer supplies 5 V, disconnect the battery and micro USB. The Windows scripts default to `stk500v1` on `COM6` at 19200 baud. Set the programmer, port and options in the Makefile before using the scripts. For USBasp, the following commands run from the build directory with AVRDUDE on your path.

Read the signature and fuses without writing anything.

```sh
avrdude -c usbasp -P usb -p m328p -n -v
```

Expect signature `0x1e950f`. Check the wiring and ISP clock if it differs. On a factory-clocked chip an older USBasp may require its slow SCK jumper.

Back up Flash and EEPROM before writing. Use new filenames for each backup.

```sh
avrdude -c usbasp -P usb -p m328p -U flash:r:before.hex:i -U eeprom:r:before.bin:r
```

The tested board uses **LFUSE F7, HFUSE D9, EFUSE FC** with a working external 16 MHz crystal. An already converted board with these values needs no fuse changes. For a fresh ATmega328P, check the crystal and programmer settings before using `make_fuses.cmd`. That script writes fuses.

Upload both images with `make_upload.cmd` or the USBasp command below. **This replaces saved calibrations.** The EEPROM tables and profile addresses changed between 1.52m and 1.57m. Keep the old EEPROM with its matching Flash image for rollback.

```sh
avrdude -c usbasp -P usb -p m328p -U flash:w:ComponentTester.hex:i -U eeprom:w:ComponentTester.eep:i
```

## Calibrate

Disconnect the programmer and ribbon cable before reconnecting the battery.

1. Select **Adjustment**. At **Create Short Circuit!**, short probes 1, 2 and 3 together. The tester detects the link automatically.
2. At **Remove Short Circuit!**, remove the link and close the empty socket. Wait for the adjustment values.
3. After successful adjustment, select **Save → #1**. A normal power-up loads profile #1. Restart and check **Show Values**.

On the converted unit marked T7, 1.57m completed calibration and measured a discharged 1000 µF capacitor on all three pairs. This version already uses the upstream 400 mV threshold in `DischargeProbes()`. Always discharge capacitors externally and verify their voltage before inserting them.

[Firmware archives](https://github.com/kubi48/TransistorTester-source/tree/master/Markus) · [Documentation](https://github.com/kubi48/TransistorTester-documentation) · [Older versions](https://github.com/kubi48/TransistorTester-old-versions)

## Pictures

| Fixed circuit | ISP connector |
| :-: | :-: |
| ![Fixed circuit](pictures/Circuit.jpg) | ![ISP connector](pictures/ISPConnector.jpg) |
| ISP connector back | ISP connector side |
| ![ISP connector back](pictures/ISPConnectorBack.jpg) | ![ISP connector side](pictures/ISPConnectorSide.jpg) |
| Transistor result of original software | Transistor result of replaced software |
| ![Transistor result of original software](pictures/Original_Transistor.jpg) | ![Transistor result of replaced software](pictures/MSoftware_Transistor.jpg) |
| Zener result of original software | Zener result of replaced software |
| ![Zener result of original software](pictures/Original_Zener.jpg) | ![Zener result of replaced software](pictures/MSoftware_Zener.jpg) |
| IR result of original software |  |
| ![IR result of original software](pictures/Original_IR.jpg) |  |
