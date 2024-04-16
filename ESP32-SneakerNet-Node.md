It is important that to SneakerNet that these materials are available for under $20USD - if you find acquiring these materials more expensive, please reach raise an [issue](https://github.com/redengin/sneakernet/issues).
# Build of Materials
Choose from the following choices to meet your budget
* ESP32 SOC
  * Standard WiFi range (ESP32-WROOM-32)
    * [Buy from Amazon](https://www.amazon.com/Teyleten-Robot-ESP-WROOM-32-Development-Microcontroller/dp/B08246MCL5)
  * Extended WiFi range (ESP32-WROOM-32U) - *increased range has not been confirmed*
    * [Buy from Amazon](https://www.amazon.com/AITRIP-ESP32-DevKitC-Development-ESP32-WROOM-32U-Bluetooth/dp/B09LMBX8WH)
    * Antenna (IPX 1.13mm)
       * [Buy from Amazon](https://www.amazon.com/DIYmalls-915MHz-Antenna-LoRa32u4-HTCC-AB02S/dp/B09W2FCW28)
* SDCARD Module
   * Micro SD (**recommended**)
     * [Buy from Amazon](https://www.amazon.com/dp/B08CMLG4D6)
   * Full Size (*only use if you have full size SDCards lying around*)
     * [Buy from Amazon](https://www.amazon.com/dp/B07XGQ863W)
* SD Card
   * Micro SD
     * [Buy from Amazon](https://www.amazon.com/dp/B09WRJJ419)
* 6x Dupont Cable (F2F 4 inch - or as short as you can find)
   * [Buy from Amazon](https://www.amazon.com/GenBasic-Piece-Female-Jumper-Wires/dp/B077N58HFK)

# Wiring up the SDCARD Module
```ditaa
+-------+       +----------+
| ESP32 |       | SDCARD   |
|       |       | MODULE   |
|       |       |          |
|     D2+-------+CS        |
|     D4+-------+MOSI/SIMO |
|     D5+-------+CLK       |
|    D18+-------+MISO/SOMI |
|       |       |          |
|   3.3V+-------+          |
|    GND+-------+          |
+-------+       +----------+

```

# Initial Software Load
finds the first connected esp32 device and flashes it with the latest released binaries
```sh
 make sneakernet.esp32
```

# Initial Content Load
You can provision your SneakerNet with content.

On your host system
* copy the files you want to serve onto the sdcard
  * SneakerNet will automatically find them (just no directories please)

