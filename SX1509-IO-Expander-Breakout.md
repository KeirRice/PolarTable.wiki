<!-- --- title: SX1509 IO Expander Breakout -->
SX1509 I/O Expander breakout provides a ready to go wrapper around the SIMTECH SX1509.
This adds an additional 16 GPIO pins that can be accesed over an I2C connection.
[Datasheet](https://cdn.sparkfun.com/assets/learn_tutorials/4/3/4/sx150x_789.pdf)

There are at least two versions of the board, the original one from Spark Fun, and a clone by CJMCU. They appear to use the same core design.

![CJMCU board](images/sx1509.jpg)

Sparkfun has an extensive [tutorial page](https://learn.sparkfun.com/tutorials/sx1509-io-expander-breakout-hookup-guide/all) on the device.
There is also an Arduino library to make interfacing with the board very easy.

Notes
* All of the output pins can generate interrupts.
* Only pins 4-7 and 12-15 can use the LED 'breathe' feature.
* All pins can do PWM.
* It has a built in debounce that can be activated per pin. The debounce happens before the interrupt is generated.

Interrupts.
The board has a single INT out signal that you connect to your Arduino. Use an interrupt enabled pin on the Arduino side like D2 or D3. When you get an interrupt signal you can query the SX1509 and get back a mask of which SX1509 pins generated the original interrupt. Then you can query just the pin value you need.

***

The SX1509 is runs at 3.3V this means that you need to provide a logic level conversion from 5v down to 3.3v if you are using an Arduino as an I2C host.

This can be done using a couple of MOS-FET N Channel Enhanced Transistors like the 2N7000 or BSS138
![Schematic for logic level converter](images/logic-level-converter-schematic.png)
You can also buy pre-made breakout boards that do this for you, like this on from [Sparkfun](https://www.sparkfun.com/products/12009).
