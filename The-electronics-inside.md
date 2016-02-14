As the project name already reveals the electronics are build around an esp8266 microcontroller. An esp8266-201 module to be precise. But any module works as long as it has four IO pins available:
  * Pins 5, 6 and 7 are used to control the tree colors. A 200 Hz PWM is used to dim the LEDs.
  * Pin 3 is attached to ground through a button.
(Pin numbers are from nodemcu and not GPIO indices, see [nodemcu documentation](http://nodemcu.readthedocs.org/en/dev/en/modules/gpio/))

## Switching the LEDs

As the esp8266 runs on 3.3 volts and the LEDs run on 12 volts I use IRLML 6244 N-Channel MOSFETs as an intermediate switch.

## Power supply
I use an external 12 volts power supply to run the lamp. For the 3.3 volts I use a small buck converter module I bought on AliExpress (http://aliexpress.com/item/Mini-3A-DC-DC-LM2596-Power-Supply-Module-5pcs/32475733964.html) to generate 4 volts followed by an TS2950-CT33 linear voltage regulator. 
Basicly I could set the stepdown to 3.3 volts and remove the linear voltage regulator, but when I was building the electronics I was too afraid I could accidentaly mess up the wiring and connect the 12 volts input to the 3.3 volts input socket, so this provided some protection. 

Now that the build is finished and I verified everything is ok I could remove it. But the power dissipation on the linear voltage regulator is so low I simply let it reside (esp8266 needs avg. 70mA@3.3V -> power dissipated = (4V - 3.3V) * 0.07A = 0.049W).

