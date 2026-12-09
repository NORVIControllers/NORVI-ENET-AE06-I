# NORVI ENET-AE06-I – Hardware Test Example

## Overview

This example demonstrates how to run a full hardware test on the NORVI ENET-AE06-I controller.

The purpose of this example is to show how to:

- Initialize the OLED display
- Read the DS3231 RTC
- Mount the microSD card
- Read the status of the 8 digital inputs
- Read the front-panel buttons
- Read the 4–20 mA analog inputs
- Check the Ethernet (W5500) connection

This example can be used as a starting point for developers building applications with NORVI controllers.

## Product Used

Product: NORVI ENET-AE06-I (ESP32-WROOM-32, 8 digital inputs, 4 × 4–20 mA analog inputs, Ethernet (W5500), microSD, DS3231 RTC, OLED display)
Platform: Arduino IDE / PlatformIO (ESP32)

[https://norvi.io](https://norvi.io)

# Purpose of This Example

The example demonstrates how to:

- Initialize the SSD1306 OLED display over I2C (SDA = GPIO 16, SCL = GPIO 17)
- Read the DS3231 RTC (I2C address 0x68, SDA = GPIO 16, SCL = GPIO 17)
- Mount the microSD card (SPI, CS = GPIO 5, MISO = GPIO 19, MOSI = GPIO 23, SCLK = GPIO 18)
- Read the 8 digital inputs (GPIO HIGH = input OFF, GPIO LOW = input ON)
- Read the front-panel button analog value on GPIO 36
- Read the four 4–20 mA analog inputs through the ADS1115 ADC (I2C address 0x48)
- Communicate over Ethernet with the W5500 (SPI, SCSn = GPIO 26, RSTn = GPIO 27, shares MISO, MOSI and SCLK with the microSD card)

Digital inputs and analog inputs, as named in the datasheet:

| Input | GPIO / ADC channel |
| ----- | ------------------ |
| Digital Input 0 | GPIO 21 |
| Digital Input 1 | GPIO 14 |
| Digital Input 2 | GPIO 33 |
| Digital Input 3 | GPIO 34 |
| Digital Input 4 | GPIO 35 |
| Digital Input 5 | GPIO 25 |
| Digital Input 6 | GPIO 32 |
| Digital Input 7 | GPIO 22 |
| A0 (Analog Input 0) | ADS1115 (0x48) AIN0 |
| A1 (Analog Input 1) | ADS1115 (0x48) AIN1 |
| A2 (Analog Input 2) | ADS1115 (0x48) AIN2 |
| A3 (Analog Input 3) | ADS1115 (0x48) AIN3 |

All results are shown on the Serial Monitor and on the OLED display.

Follow the steps below to run the example:

### 1. Hardware Connections

- Power the controller with 24 V DC.
- Connect the mini USB cable to your computer.
- Insert a microSD card (for the SD test).
- Connect an Ethernet cable from the controller to your network (for the Ethernet test).
- Connect digital input signals (18–32 V DC, sink or source) to the 8 digital inputs.
- Connect 4–20 mA signals to the 4 analog inputs.
- Ensure signals are within the supported input range.

### 2. Configure the Program

No additional user configuration is required for this example before upload.

### 3. Upload the Program

- Open the example program in Arduino IDE / PlatformIO
- Select the board **ESP32 Dev Module** and the correct port
- Upload the program to the NORVI controller

### 4. Observe the Serial Monitor

Open the Serial Monitor at the baud rate set in `Serial.begin()` in the sketch.

When the program runs successfully, the Serial Monitor shows the results of each test listed in the Overview.

### How to Validate the Example

To verify the example works correctly:

1. Confirm the OLED display turns on
2. Confirm the RTC prints a valid date and time
3. Confirm the SD card mounts and the card details are printed
4. Confirm all 8 digital input states show 1 when nothing is connected (the inputs are internally pulled up)
5. Apply a valid signal (18–32 V DC) to each digital input one by one and observe the printed value change from 1 to 0, with the input side LED indicator glowing
6. Apply a current between 4 mA and 20 mA to each analog input and confirm the matching reading changes
7. Press each front-panel button and confirm the button value changes
8. With the Ethernet cable connected, confirm the Ethernet connection is detected

### Device Preparation / Configuration

Before running the example ensure:

- The controller is powered correctly
- Required signals are connected
- Any required configuration is completed

## Required Libraries

Install the following libraries before compiling.

- SPI
- Wire
- Adafruit_GFX
- Adafruit_SSD1306
- Adafruit_ADS1X15
- SD
- RTClib
- Ethernet

Installation:

1. Open Arduino IDE
2. Go to Library Manager
3. Search and install the required libraries (SPI, Wire and SD are included with the ESP32 core)

## Limitations

- This example is provided for demonstration purposes
- The microSD card and the Ethernet controller share the same SPI pins (MISO, MOSI and SCLK), each with its own chip select
- The analog inputs are read through the ADS1115 and are not converted to mA unless the sketch does so

## Safety Notes

- Do not exceed the rated input voltage (digital inputs 32 V DC maximum, analog inputs 38 V DC maximum)
- Ensure proper grounding
- Disconnect power before wiring
- Incorrect wiring may damage the controller

Date: 09/12/2026  
Verified By: Kaveesha

## Support

Documentation: [https://norvi.io/docs](https://norvi.io/docs)

User guide: https://norvi.io/docs/norvi-enet-ae06-i-user-guide/ 

For additional support or inquiries, contact the NORVI support team ([support@norvi.io](mailto:support@norvi.io)).

Datasheet : https://norvi.io/docs/norvi-enet-ae06-i-datasheet/

## License

This example is provided for development and educational purposes.