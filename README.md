# Wi-Fi sensor node (MSP430 + ESP8266)

A small board that measures temperature and light and sends the readings to a live chart. University project, Kocaeli University, 2018.

## What it does

- Reads temperature from an LM35 sensor and light level from an LDR.
- Runs on an MSP430G2553 microcontroller.
- Sends the readings to [ThingSpeak](https://thingspeak.com) through an ESP8266 Wi-Fi module.

## Files

| File | Contents |
|---|---|
| `C_CODE_IAR.c` | Firmware, for IAR Embedded Workbench |
| `Schematic_AltiumDesigner.SchDoc`, `PCB_AltiumDesigner.PcbDoc` | Schematic and board, Altium Designer |
| `REPORT.pdf` | Full write-up |

## Set it up

At the top of `C_CODE_IAR.c`, replace `YOUR_WIFI_NAME`, `YOUR_WIFI_PASSWORD` and `YOUR_THINGSPEAK_WRITE_KEY` with your own values. Do not commit them.
