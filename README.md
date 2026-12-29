# ESP32 Masterclass Examples

Examples of the free course "Masterclass ESP32" by Fábio Souza.

The course is available at:
https://cursos.embarcados.com.br/cursos/crie-o-seu-primeiro-projeto-com-esp-idf/

## Examples

| Folder | What it does |
| ------ | ------------ |
| [01-hello-world](01-hello-world) | Prints a message on the console |
| [02-blink-led](02-blink-led) | Blinks an LED |
| [03-led-web-page](03-led-web-page) | Creates a Wi-Fi network and a web page to control an LED from the phone |

## How to Use

1. Click *Code > Download ZIP* and extract the file to a folder with a short name, without spaces or accents.
2. Open the folder of one example in VS Code, not the whole repository.
3. Read the `README.md` of the example.
4. Build, flash and open the monitor in VS Code, or run in the terminal:

```bash
idf.py -p PORT build flash monitor
```

Replace `PORT` with the serial port of your board. The examples build with ESP-IDF 6.1 and 5.5.

When switching ESP-IDF versions, delete the `build` folder and the `sdkconfig` and `dependencies.lock` files before building.

## Using Another Board

The examples are ready for boards with the original ESP32, such as the ESP32 DevKit. To use another chip of the family, such as the ESP32-S2 of the Franzininho WiFi:

1. **Select the chip** before changing anything else, for example `idf.py set-target esp32s2`. In VS Code, use *ESP-IDF: Set Espressif Device Target*.
2. **Check the LED pin.** GPIO numbers are different on each board.
3. **Check the flash size.** The examples use 4 MB. If your board is different, change it in *Serial flasher config > Flash size*, in `idf.py menuconfig`.

## The Board Does Not Show Up?

- Use a USB data cable. Some cables only charge.
- Most ESP32 boards have a USB-to-serial converter, usually a CP210x or a CH340. If no port appears on Windows, install the driver of the converter of your board.
- If flashing stops at `Connecting...`, hold the BOOT button until it starts.

## Next Steps

- [ESP32 Iniciante](https://cursos.embarcados.com.br/cursos/esp32-iniciante-fundamentos-e-primeiros/): GPIO, interrupts, PWM, ADC, DAC and components
- [Academia ESP32 Profissional](https://cursos.embarcados.com.br/cursos/academia-esp32-profissional/): the complete path

## License

[Creative Commons Attribution 4.0 International](http://creativecommons.org/licenses/by/4.0/)
