## Blink LED

**Board:** ESP32 DevKit or any board with a chip of the ESP32 family  
**ESP-IDF:** builds with 6.1 and 5.5

### How to use

1. If your chip is not the original ESP32, select it, for example `idf.py set-target esp32s3`.
2. Check `LED_PIN` in `main/main.c`. Many ESP32 boards have an LED on GPIO2. On the Franzininho WiFi, use GPIO21.
3. Run `idf.py build flash monitor`.

If your board has no LED on that pin, connect one in series with a 330 Ω resistor, between the pin and GND. The addressable RGB LED (WS2812) of some boards does not work with this example.

Using another board? See [Using Another Board](../README.md#using-another-board).

### About

The LED turns on and off every second, and the state is printed on the console.

This code is part of the free course "Masterclass ESP32" by Fábio Souza
The course is available on https://cursos.embarcados.com.br/cursos/crie-o-seu-primeiro-projeto-com-esp-idf/

This example code Creative Commons Attribution 4.0 International License. When using the code, you must keep the above copyright notice, this list of conditions and the following disclaimer in the source code. (http://creativecommons.org/licenses/by/4.0/)

    Author: Fábio Souza
    This code is for teaching purposes only.
    No warranty of any kind is provided.
