# Getting started with the Grove Arduino Kit

## What is Grove?

Grove provides an easy way to connect sensors(components that can measure things) and actuators(components that produce movement/light/sound) to an Arduino microcontroller. Where the usual prototyping is done on breadboards, with messy wiring, Grove uses an uniform connection system so all modulus are plug-and-play. This means you don’t have to worry as much about connecting everything correctly, and can spend more time on ideation and implementations.

[[images/grovebot/messybreadboard_tidygrove.png]]

## 1. Installing the Arduino IDE

In order to be able to upload code to the Arduino, the Arduino IDE is needed.
You can install the latest version from https://www.arduino.cc/en/software.

You can find detailed instructions on how to install the IDE here for [MacOS](https://docs.arduino.cc/software/ide-v1/tutorials/macOS) and [Windows](https://docs.arduino.cc/software/ide-v1/tutorials/Windows)
(*The Windows-store version may cause some problems, so it’s recommended to install it from the website directly)

During the installation process, make sure to check all the boxes and give permission to install all drivers

## 2. Navigating the Arduino IDE

You can find a detailed explanation of the Arduino IDE here (https://docs.arduino.cc/software/ide-v1/tutorials/arduino-ide-v1-basics)

To get started, please follow the tutorial below. 

It covers how to:
* Connect the Arduino
* Verify and upload sketches to the Arduino
* Run the ‘blink’ program

https://create.arduino.cc/projecthub/yeshvanth_muniraj/getting-started-with-arduino-bcb879


[maybe extra tutorial needed]

# Building GroveBot

Now that everything is set up, we can start building our first robot using Grove!

We’ll be recreating the example below, consisting of 2 hexagonal LED-matrices (eyes), 2 speakers (ears) with a MP3 module, a face-tracking camera and a touch-sensor.

The robot is based on the [EyePi](https://edwindertien.nl/animatronics/eyepi/)

## MP3 Player/Touch sensor

* First, put the **_Grove shield_** onto the Arduino.
* Make sure the little VCC switch on the side is set to **_+5V_**
* Then, connect the **_Touch Sensor_** module to **_A0_** on the Grove shield.
* Then, connect the **_MP3 Module_** to **_D2_** on the Grove shield.
* Connect **_audio-jack_** of the speakers with the connector on the MP3 module.
* Connect the **_USB cable_** to any USB power source (Laptop, power brick, powerbank, etc.).
* We’ll still need some files to play. Put a few **_MP3 files_** onto the micro-SD card and put the micro-SD into the MP3 module. You can create your own audio files, by recording them yourself or using e.g. https://ttsmp3.com/. For simplicity we’ll just use [link to zip containing example MP3] for now.

