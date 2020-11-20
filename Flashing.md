If you want to use a different firmware release, a new release or [run your own code](https://github.com/bastelgarage/co2ampel/wiki/Hacking) then you have to flash your CO2-Ampel.

## Requirements

- [Arduino IDE](https://www.arduino.cc/en/software) installed
- Support for [ESP8266 devices present](https://github.com/esp8266/Arduino)
- USB cable

## Usage

- Connect your CO2-Ampel to your laptop/computer
- Load the code into the Arduino IDE. "File -> Open...", go the folder there the code is located and choose `ampel-main.ino` under "ampel" to load all files.
- Go to "Tools -> Boards -> ESP8266 Boards (2.x.x)" and choose "NodeMCU 1.0 (ESP-12E Module)"
- Select the port where your CO2-Ampel is connected, "Tools -> Ports"
- Upload your code