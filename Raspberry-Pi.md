# Raspberry Pi

## Device
I'm using the now discontinued [Raspberry Pi 1 - Model B](https://pishop.nz/Raspberry-Pi-B/).
It's running an ARM CPU at 700MHz and using a broadcom [BCM2835](https://www.raspberrypi.org/documentation/hardware/raspberrypi/bcm2835/README.md) SoC.

For the operating system, I'm using Raspbian GNU/Linux 8.0 (jessie)

## GPIO

![Pinout diagram for the Raspberry Pi](images/rpi-pinout.png)  
[Image by pighixxx](http://www.pighixxx.net/)

## I2C

The BCM2835 has hardware support for I2C in both Master and Slave modes. Unfortunately the early model Raspberry Pi models only take advantage of the Master mode.  
[Source](https://elinux.org/RPi_BCM2835_GPIOs)  
[Source](https://www.raspberrypi.org/forums/viewtopic.php?f=44&t=44482)

Even if the hardware was connected there are also limitations at the kernel layer of Raspbian.  
[Source](https://www.raspberrypi.org/forums/viewtopic.php?t=87804)

The options for my project are to:
1. Redesign the system so the Arduino is in slave mode.

   This would stop the Arduino from directly talking to the SX5109 board.

1. Redesign the system to support multi-master mode.

   This would force the Arduino to be swapping between Master and Slave mode. More complex and would likely require another signal line between Arduino and Pi to manage the swaps.

1. Use another protocol like SPI.

   Requires at least three additional connections between Arduino and Pi. We are also already using the SPI hardware on the Arduino side.

1. Write our own bit bashed I2C slave mode communication using a pair of GPIO pins.

   How hard could it be...











