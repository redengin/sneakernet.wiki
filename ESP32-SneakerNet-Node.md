
![1](https://github.com/user-attachments/assets/87fa746a-5581-4895-afb8-e9db921422f8)

# Build of Materials
Choose from the following choices to meet your budget
* ESP32 SOC (buy one without the pins soldered on to simplify your build)
  * Standard WiFi range (ESP32-WROOM-32)
    * [Buy from Amazon](https://www.amazon.com/DORHEA-Development-Unassembled-NodeMCU-32S-Microcontroller/dp/B08DQQ8CBP)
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

# Wiring up the SDCARD Module
```ditaa
+-------+       +---------------+
| ESP32 |       | SDCARD        |
|       |       | MODULE        |
|       |       |               |
|   3.3V+-------+3v3            |
|    GND+-------+CS----------+  |
|    D15+-------+MOSI/SIMO   |  |
|     D2+-------+CLK         |  |
|     D4+-------+MISO/SOMI   |  |
|       |       |GND---------+  |
+-------+       +---------------+
```
## Using straight-pinthru for microSD module
![PXL_20250223_034250628 MP](https://github.com/user-attachments/assets/fcbf45fd-c81d-47f0-b88d-b89a6e08c71b)
### **NOTE:** The microSd module's CS and GND are wired together (via the black wire)

# Initial Software Load
finds the first connected esp32 device and flashes it with the latest released binaries
```sh
 make sneakernet.esp32
```

# Initial Content Load
You can provision your SneakerNet with content.

On your host system
* copy the files you want to serve onto the sdcard
  * SneakerNet will automatically find them

