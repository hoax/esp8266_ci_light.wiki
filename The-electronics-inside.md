As the project name already reveals the electronics are build around an esp8266 microcontroller. An esp8266-201 module to be precise. But any module works as long as it has four IO pins available:
  * Pins 5, 6 and 7 are used to control the tree colors. A 200 Hz PWM is used to dim the LEDs.
  * Pin 3 is attached to ground through a button.
(Pin numbers are from nodemcu and not GPIO indices, see [nodemcu documentation](http://nodemcu.readthedocs.org/en/dev/en/modules/gpio/))

## Switching the LEDs

As the esp8266 runs on 3.3 volts and the LEDs run on 12 volts I use [IRLML 6244](http://www.irf.com/product-info/datasheets/data/irlml6244pbf.pdf) N-Channel MOSFETs as an intermediate switch.

## Power supply
I use an external 12 volts power supply to run the lamp. For the 3.3 volts I use a small buck converter module I bought on AliExpress (http://aliexpress.com/item/Mini-3A-DC-DC-LM2596-Power-Supply-Module-5pcs/32475733964.html) to generate 3.9 volts followed by an TS2950-CT33 linear voltage regulator for the final 3.3 volts. 
Basicly I could set the buck converter to 3.3 volts and remove the linear voltage regulator, but when I was building the electronics I was too afraid I could accidentally mess up the wiring and connect the 12 volts input to the internal 3.3 volts input socket, so this provided some protection. 

Now that the build is finished and I verified everything is ok I could remove it. But the power dissipation on the linear voltage regulator is so low I simply let it reside (esp8266 needs avg. 70mA@3.3V -> power dissipated = (3.9V - 3.3V) * 0.07A = 0.042W).

## Schematic and circuit board

###Schematic:
![schematic](https://github.com/hoax/esp8266_ci_light/blob/documentation/images/cilight-schematic.png)

### Top view with esp8266 in place
The heat shrink tubing contains the stepdown module. I added the tubing to prevent any changes on the potentiometer which sets the output voltage.

The tree pairs of Wago 236 connectors are for the LEDs, orange is 12 volts and blue the switched ground connection. The connector block on the right side is for the power supply: blue is ground, orange (middle) is 12 volts and orange (left) is 3.9 volts (or something close to that, remember the linear voltage regulator behind that connector).
![top view with esp8266](https://github.com/hoax/esp8266_ci_light/blob/documentation/images/10_electronics_top_with_esp8266.jpg)

### Top view without esp8266 in place:
The three pin connector on top of the board provides access to the serial port of the esp8266 to enable in-circuit-programming and basic debugging.

The three pin connector at the left provides access to 3.3v, GND and pin 2 (gpio 4) but is currently not used (hence not included in the schematic).

![top view without esp8266](https://github.com/hoax/esp8266_ci_light/blob/documentation/images/11_electronics_top_without_esp8266.jpg)

### Bottom view:
These three black components are the N-Channel MOSFETS ([IRLML 6244](http://www.irf.com/product-info/datasheets/data/irlml6244pbf.pdf))
![bottom view](https://github.com/hoax/esp8266_ci_light/blob/documentation/images/12_electrionics_bottom.jpg)