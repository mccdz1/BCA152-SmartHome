# Lab 5 · Smart Home

Open **Lab 5 - Smart Home.code-workspace** in VS Code. Keep both folders beside Lab5RainMaker.h. The projects use PlatformIO with native ESP-IDF C and Espressif RainMaker. Each board runs independently.

## Breadboard 1 · ESP32-WROOM smart plug

| Part | Connection |
|---|---|
| 1-channel optoisolated relay | IN → GPIO25, GND → GND, VCC → rated supply. Use a 3.3 V compatible input. |
| Indicator LED | GPIO26 → long leg, short leg → 220 Ω → GND |
| Push button | GPIO27 → switch → GND, using opposite contacts. Internal pull-up enabled. |

Keep COM, NO and NC empty for bench tests. The relay defaults to active-high like Lab 2. For a low-trigger module change ACTIVE_LOW to true in Breadboard 1's src/main.c before uploading. Press once to toggle the LED and relay. Press again to turn them off.

## Breadboard 2 · ESP32-WROOM multisensor

All three I²C modules share the same four lines. Follow each module's printed pin labels.

| Module | Supply | Ground | SDA | SCL | I²C address |
|---|---|---|---|---|---|
| BME280 | 3V3 | GND | GPIO23 | GPIO22 | 0x76 or 0x77 |
| TSL2561 | 3V3 | GND | GPIO23 | GPIO22 | 0x39 floating, 0x29 grounded or 0x49 high |
| SSD1306 OLED 128×64 | 3V3 | GND | GPIO23 | GPIO22 | 0x3C or 0x3D |

Check for three OK messages on startup. Cover and uncover the TSL2561. The display shows temperature, relative humidity, lux and light level. The lab scale reaches 100 at 2048 lux. RainMaker gets temperature, humidity and light level about every 15 seconds. If a sensor is missing, check its wiring with power disconnected, then restart. Missing readings skip updates, so the app may show an initial zero or an older value.

## Upload and pair one board at a time

1. Connect only the intended board. Uploading replaces any previous lab firmware on that board.
2. Right-click the corresponding breadboard folder in VS Code and select **Open in Integrated Terminal**. Run this from inside that folder.

   ```sh
   pio run -t upload -t monitor
   ```

3. Monitor at 115200 baud. On a fresh board, use **ESP RainMaker → Add Device** to scan the pairing QR from the terminal. If the QR is missed, tap EN with the monitor open. Use the printed QR link if needed. Keep pairing details private. Enable Bluetooth and use a 2.4 GHz Wi-Fi network.
4. BB1 pairs as PROV_BB1_… and BB2 as PROV_BB2_…. Use the same RainMaker account. Existing Wi-Fi credentials from an earlier project can cause pairing to be skipped.
5. Press Ctrl+C to close the monitor. Repeat for the other board, then power both. Verify **Lab 5 Plug** responds to the app and button. Verify **Lab 5 Multisensor** changes under a flashlight.
6. In RainMaker, configure the lab automation to switch the plug off when Light intensity is greater than 25 (the OLED LEVEL percentage). Test with the relay contacts empty. Alexa requires separate account linking and discovery through the ESP RainMaker skill.

## VS Code shortcuts

Choose **Terminal → Run Task** and select **Lab 5 BB1** or **Lab 5 BB2** with **Build**, **Monitor**, or **Upload and monitor**. Monitor uses the hub ports detected during setup (BB1 on usbserial-1140 and BB2 on usbserial-0001). Both can stay connected for monitoring. For **Upload and monitor**, connect only the intended board because upload uses automatic port selection. Tap EN to show pairing again on an unpaired board. Close the monitor with Ctrl+C before uploading.

Both projects use 115200 baud for the USB hub. If both boards are connected, run `pio device list` and identify each by unplugging one at a time. From the matching folder, use `pio device monitor -p /dev/cu.usbserial-PORT -b 115200` with the actual port suffix. Ports can change when you move the cables.
