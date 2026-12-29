## Blink LED

**Board:** Franzininho WiFi LAB01 (ESP32-S2) or any board with an ESP32  
**ESP-IDF:** builds with 6.1 and 5.5

### How to use

1. If your board is not an ESP32-S2, select the chip, for example `idf.py set-target esp32`.
2. Check the pins in `main/main.c`: `LED_PIN_1` (GPIO21) and `LED_PIN_2` (GPIO33). On another board, change both before flashing. The ESP32-C3 and the ESP32-C6, for example, have no GPIO33.
3. Run `idf.py build flash monitor`.

If your board has no LED on these pins, connect one to each pin, in series with a 330 Ω resistor, to GND. The addressable RGB LED (WS2812) of some boards does not work with this example.

Using another board? See [Using Another Board](../README.md#using-another-board).

### About

The two LEDs blink, one at a time, and the state is printed on the console.

This code is part of the free course "Masterclass ESP32" by Fábio Souza
The course is available on https://cursos.embarcados.com.br/cursos/crie-o-seu-primeiro-projeto-com-esp-idf/

This example code Creative Commons Attribution 4.0 International License. When using the code, you must keep the above copyright notice, this list of conditions and the following disclaimer in the source code. (http://creativecommons.org/licenses/by/4.0/)

    Author: Fábio Souza
    This code is for teaching purposes only.
    No warranty of any kind is provided.
