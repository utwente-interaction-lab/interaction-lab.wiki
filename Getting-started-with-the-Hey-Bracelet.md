# Hey Bracelet

## Introduction
It's a wearable that mimics human touch by producing a gentle squeeze of various intensities on the wrist remotely through Bluetooth and internet. The wristband contracts a bit to give a squeezing sensation. This touch is sent via Bluetooth to the smartphone and the HEY app, which then sends the touch to the other connected phone and HEY Bracelet via the Internet 

- **Feedback:** Sensation of someone squeezing your wrist lightly with their thumb and index finger.
- **Made of Materials:** ABS plastic and Silicon.
- **Dimensions:**  Length Hey body = 5,5cm, <br />
                   Height Hey body = 1,4cm (at highest point), <br />
                   Total length incl. wristband = 23,5cm

- **Connectivity:** Hey App is supported in Android 9 and up, plus iOS 12 and up. Connected via Bluetooth to the smartphone with an active Internet connection. Not supported for Windows see [here](#How-to-Get-it-Started).

We have programming access to control the bracelets individually which can be used further in other use cases and projects. Contact Lab Manager [Daniel Davison](mailto:d.p.davison@utwente.nl) or use general contact e-mail address: [interaction-lab-eemcs@utwente.nl](mailto:interaction-lab-eemcs@utwente.nl).

## In the Box
- 2x HEY Bracelets in either black or white
- 2x Micro USB cable for charging in either black or white
- 1x Quick Start Guide

## How to Get it Started
- **General Setup**
  - Charge the bracelets.
  - Download Hey App
    - Setup Account
  - Device Setup
    - Pair Hey bracelet to smartphone
    - Connect to remote user 
    - Email address of remote user
    - Send invite
  - Test bracelet <br />

- **Additional Customisation Support:**
  - Bluetooth setup for Windows
    The company's node-js snippet uses noble (node-js bluetooth low energy), which has problems on Windows because it requires raw access to bluetooth devices, which is not supported on newer Windows workstations.
This can be bypassed in some cases by installing an external WinUSB driver, which registers the bluetooth device as a USB device for raw access (can be referred [here] (https://github.com/noble/node-bluetooth-hci-socket#windows) [or here] (https://stackoverflow.com/questions/61210365/node-js-ble-api-for-windows-requires-external-dongle))




## Useful Links and Documents
