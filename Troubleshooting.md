# Troubleshooting

## Which firmware release am I running?

Connect your CO2-Ampel with an USB cable to your laptop or desktop computer. You need a terminal emulator (e.g., `minicom`, `pico` or `putty`). If you have the Arduino IDE installed then "Tools -> Serial monitor".

Your CO2-Ampel is printing log messages to the serial console. This includes the used firmware release.

```text
Firmware release: 4.3
```

## How can I connect to a different WLAN network?

Press the button on the back of the CO2-Ampel two times and connect with your smartphone or laptop to Wifi network `co2ampel`. The web interface to adjust your settings is located at 192.168.4.1.


## How can I calibrate the Sensirion SCD30 sensor?

Starting with the 4.2 firmware release, by pressing the button behind the hole of the back of the case.

## My CO2-Ampel is completely broken! Nothing is working!

Install `esptool` and use it to erase the flash of the ESP8266 board. Adjust the port as needed.

```bash
$ esptool --port /dev/ttyUSB0 erase_flash
```

Now, [flash](https://github.com/bastelgarage/co2ampel/wiki/Flashing) a new firmware.

## I think that part X is broken?

Check the [`testing` directory](https://github.com/bastelgarage/co2ampel/tree/master/testing) in this repository. We provide some simple test sketches which allows you to test the different hardware parts of the CO2-Ampel. Upload the sketches which the Arduino IDE and monitor the serial console.