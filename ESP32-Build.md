# Build of Materials
* ESP32 SOC
  * Standard WiFi range (ESP32-WROOM-32)
    * [Buy from Amazon](https://www.amazon.com/Teyleten-Robot-ESP-WROOM-32-Development-Microcontroller/dp/B08246MCL5)
  * Extended WiFI range (ESP32-WROOM-32U)
    * [Buy from Amazon](https://www.amazon.com/AITRIP-ESP32-DevKitC-Development-ESP32-WROOM-32U-Bluetooth/dp/B09LMBX8WH)
    * Antenna (IPX 1.13mm)
       * [Buy from Amazon](https://www.amazon.com/DIYmalls-915MHz-Antenna-LoRa32u4-HTCC-AB02S/dp/B09W2FCW28)
* SDCARD Module
   * Micro SD
     * [Buy from Amazon](https://www.amazon.com/dp/B08CMLG4D6)
   * Full Size (only use if you have full size SDCards lying around)
     * [Buy from Amazon](https://www.amazon.com/dp/B07XGQ863W)
* SD Card
   * Micro SD
     * [Buy from Amazon](https://www.amazon.com/dp/B09WRJJ419)
* 6x Dupont Cable (F2F 4 inch - or as short as you can find)
   * [Buy from Amazon](https://www.amazon.com/GenBasic-Piece-Female-Jumper-Wires/dp/B077N58HFK)

# Wiring up the SDCARD Module
```ditaa {cmd=true args=["-E"]}
+-------+       +----------+
| ESP32 |       | SDCARD   |
|       |       | MODULE   |
|       |       |          |
|      2+-------+CS        |
|      4+-------+MOSI/SIMO |
|      5+-------+CLK       |
|     18+-------+MISO/SOMI |
|       |       |          |
|   3.3V+-------+          |
|    GND+-------+          |
+-------+       +----------+

```

# Initial Software Load
[Espressif Getting Started](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/)

Use idf.py provided by Espressif once inside the `Sneakernet/firmware/esp32` directory.
```sh
idf.py build && idf.py flash
```
