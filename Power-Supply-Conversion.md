# Power Supply Conversion

I got hold of a EMACS GIN-6350P server power supply that I want to use as a bench-top supply. I haven't been able to fine any low level documentation. Everything is at the level of how to install it into a redundant power chassis.

## Specifications
[Input/output specification](images/emacs_GIN-6350P.jpg)

Input |   |
--- | ---
Voltage | 100-240V
Frequency | 60-50Hz
Current | 8-5A

Output |  |
--- | ---
+3.3 | 20A
+5V | 35A
+12V | 22A
|   |   |
+5V (Standby) | 2A
|   |   |
-5V | 0.5A
-12V | 0.8A

Total output 350W (max)

+5V & +3.3V shared total 35A (max)


## Connector

[Edge Connector](images/edge_connector.jpg)

## Interface

This is my current best guess at the interface.

Pin | On State | Standby State | Shared Rail | Notes
--- | --- | --- | --- | ---
1 | -5V
2 | 5V | | X
3 | 5V | | X
4 | GND | | G
5 | 3.3V | | Y
6 | 3.3V | | Y
7 | 12V | | Z
8 |
9 | 6.14V | | | Maybe PWR_OK signal?
10 | 5V |   |   | PS_On signal. Ground with 500Ohm resistor to turn on
11 | 5V | 5V |  | Standby Power
12 | -12V
13 | 5V | | X
14 | GND | | G
15 | 3.3V | | Y
16 | 12V | | Z
17 | 12V | | Z
18 | 5V |  |  | Signal ?
19 | 5V |  |  | Signal ?
20 | 3.3V |  |  | Signal ?
