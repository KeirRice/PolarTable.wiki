# Arduino

## Duemilenove

Running with an ATMEGA 328P this has given me no troubles at all after 10 years of infrequent use.

## Uno (Clone)

[UNO R3 CH340G+MEGA328P Chip 16Mhz UNO R3 for Arduino.](https://www.aliexpress.com/item/1pcs-UNO-R3-CH340G-MEGA328P-for-Arduino-UNO-R3-NO-USB-CABLE/32556087234.html?spm=a2g0s.9042311.0.0.27424c4ddlGgZq)

~4.00NZD per device. One limitation is that the chip is in a quad flat pack form (The 328p-AU?). This means you can't remove it to use on breadboard prototypes or as a pass-through to upload sketches to a breadboarded chip.

It uses the CH340G chipset for the USB connection.


## Nano Mini USB (Clone)

[Nano Mini USB with the bootloader compatible Nano 3.0 controller for Arduino CH340 USB driver 16Mhz Nano v3.0 ATMEGA328P](https://www.aliexpress.com/item/Freeshipping-Nano-3-0-controller-compatible-for-arduino-nano-CH340-USB-driver-NO-CABLE/32341832857.html?spm=a2g0s.9042311.0.0.27424c4ddlGgZq)

~3.00NZD per device. Shipped with headers to solder on your self. One small issue is the USB connectors are USB mini which is nowhere near as common as the newer USB micro plugs all the Android phones use.

**CAUTION** Triple check your wiring before turning on this device. I managed to burn out the USB driver on mine by shorting it out. I think the model I'm using is missing a diode on the power line that would have helped.

It uses the CH340G chipset for the USB connection.

## ATMEGA328P (Standalone Chip)

[ATMEGA328P MCU IC with Arduino UNO Bootloader and 16MHz Crystal](https://www.jaycar.co.nz/atmega328p-mcu-ic-with-arduino-uno-bootloader-and-16mhz-crystal/p/ZZ8727)

~15.00NZD for the chip and a 16Mhz crystal for a local electronics shop.

This came with a bootloader already installed on it but I kept running into communication errors when trying to upload sketches.

I ending up using the [Arduino to breadboard](https://www.arduino.cc/en/Tutorial/ArduinoToBreadboard) guide to reflash the bootloader. Then used a Duemilenove with its ATMEGA chip removed at a dedicated programmer.