# Hardware

This page describes the used parts to build the CO2-Ampel. This allows you to build your own. If you don't want to collect the needed parts or are looking for the finished product, please check our [online shop](https://www.bastelgarage.ch/co2-ampel-mit-smileys-und-balkenanzeige) for further details.

## Board

ESP8266 development board (WeMos D1 mini)

## Sensors

### [Sensirion SCD30](https://www.bastelgarage.ch/co2-sensor-scd30-sensirion)

- Operating voltage: 3.3 V – 5.5 V
- Interface: UART oder I2C
- I2C addresse: 0x61
- CO2 sensor specifications:
  - Measuring range: 0 – 40'000 ppm
  - Accuracy: +-30 ppm (25 °C, 400 – 10'000 ppm)
  - Temperature resistance: 2.5 ppm / °C (0-50 °C)
- Humidity sensor specification:
  - Measuring range: 0 bis 100 %RH
  - Accuracy: +-3 % RH (0 bis 100% RH)
  - Repeatability 0.1 % RH
- Temperature sensor specification:
  - Measuring range: -40 °C bis 70 °C
  - Accuracy: +-0.4 °C
  - Repeatability: 0.1 °C

### Brightness LDR (Light Dependent Resistor)

Connected to analog pin (A0).

- Interface: analog

## Visualization

Connected to GPIO15/D8.

- LED strip (12 LEDs) WS2812B

## Case

3D printed with PLA.