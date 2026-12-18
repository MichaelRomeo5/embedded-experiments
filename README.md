# Raspberry Pi Pico GPIO experiments

Three MicroPython programs drive the same LED on GP22. The first uses a timed loop. The next two respond to a push button and an infrared sensor, so you can compare two ways of reading an active-low input.

| Experiment | Source | Expected behavior |
| --- | --- | --- |
| [Blinking LED](Blinking-LED/) | [main.py](Blinking-LED/main.py) | Toggles every 250 ms for two full cycles per second. |
| [Push button](Button-LED/) | [main.py](Button-LED/main.py) | Lights while the button is pressed and turns off when released. |
| [IR sensor](IR-Sensor-LED/) | [main.py](IR-Sensor-LED/main.py) | Lights when the sensor detects an object and drives its output low. |

## Run an experiment

I used a Raspberry Pi Pico, MicroPython, and Thonny. The hardware includes a breadboard, an external LED with a series resistor, a push button, and a digital IR sensor.

1. Start with the blinking LED to check the GP22 output independently.
2. In Thonny, select the MicroPython interpreter for the Pico and open the corresponding `main.py` file.
3. Run one program at a time. Stop the current program before switching examples. The button and IR examples both use GP14 for input.

## Why the input configuration changes

Both programs turn the LED on when GP14 reads `0`. The difference is what sets the input level.

- **Button** — `Pin(14, Pin.IN, Pin.PULL_UP)` keeps the input high while the switch is open. Pressing the button pulls it low.
- **IR sensor** — `Pin(14, Pin.IN)` reads the module’s digital output. This example assumes the module signals detection with a low level.

If the LED blinks correctly but never responds to the sensor, check the value of GP14 with and without an object in range. This isolates the input from the LED circuit.
