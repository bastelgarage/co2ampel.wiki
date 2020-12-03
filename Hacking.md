The CO2-Ampel is a device that can easily be "hacked". This means that you can add your own extensions, create modifications or run your own code on it. The device is also very easy to repair if one part is broken.

Basic facts:

- Circuit board is designed for SCD30 and MH-Z19B sensors. SCD30 is the default sensor
- Communication to the [Sensirion SCD30](https://www.bastelgarage.ch/co2-sensor-scd30-sensirion) happens over i2c. Its address is **0x61**. 
- SDA: GPIO4/D2, SCL: GPIO5/D1
- The LDR is connected to the analog pin AO/ADC
- The WS2812B are connected to pin GPIO15/D8
- The button is connected to GPIO0/D3
- Resistor:
  - R1: 470 Ohm
  - R3: 10 kOhm
  - R4: 0 Ohm (Bridge for the SCD30, needed for a MH-Z19B)

If you have a cool modification, please let us know.