# Getting started with the Grove Arduino Kit

## What is Grove?

<img width="400px" align="right" src="/utwente-interaction-lab/interaction-lab/wiki/images/grovebot/messybreadboard_tidygrove.png">

Grove provides an easy way to connect sensors(components that can measure things) and actuators(components that produce movement/light/sound) to an Arduino microcontroller. Where the usual prototyping is done on breadboards, with messy wiring, Grove uses an uniform connection system so all modulus are plug-and-play. This means you don’t have to worry as much about connecting everything correctly, and can spend more time on ideation and implementations.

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


* Next, we’ll need to install the Grove MP3 library. To do this, go to Sketch->Import Library->Manage Libraries. Search for ‘Grove Serial MP3 Player V2.0’ and click ‘install’

Now run the following code:

```
// Let's start by including the needed libraries
#include <MP3Player_KT403A.h>
#include <SoftwareSerial.h>

// Then we define global constants
#define TOUCH_PIN  A0

// And the rest
SoftwareSerial mp3(2, 3);
bool prev_touch_value = 0;

void setup() {
  // put your setup code here, to run once:
  pinMode(TOUCH_PIN, INPUT);  // Since we want to read the value of the touch sensor, we set it to INPUT

  // MP3
  mp3.begin(9600);            // Open a connection to the MP3 module
  delay(100);                 // Wait 0.1 seconds for the MP3 player to boot up
  SelectPlayerDevice(0x02);   // Select SD card as the player device.
  SetVolume(0x1E);            // Set the volume, the range is 0x00 to 0x1E.
}

void loop() {
  // put your main code here, to run repeatedly:
  bool touch_value = digitalRead(TOUCH_PIN);  // Get the current state of the touch sensor (true/1 = touching, false/0 = not touching)
  if (touch_value && !prev_touch_value) {     // If we are touching the sensor now, but weren't previously;
    PlayNext();                               // Play the next MP3 file
  }
  prev_touch_value = touch_value;             // Store the previous touch state
}
```

You should now be able to press the touch sensor and make a MP3 file play!

## LED Matrices

Next, connect the 2 hexagonal LED matrices to D3 on the Grove shield. Since the LED matrices are built upon the WS2812B LEDs, commonly used in LED strips, we can chain together as many as we want, while only using one Grove connector.

Make sure that the signal from the Arduino goes to the connector marked as ‘in’ on the LED module, and goes out from the connector market as ‘out’.

Next, we’ll need to install the Adafruit Neopixel library. To do this, go to Sketch->Import Library->Manage Libraries. Search for ‘Adafruit NeoPixel’ and click ‘install’

We can make sure everything is connected properly by running the example code:

* Go to File->Examples->Adafruit NeoPixel->strandtest

* Change LED_PIN to 4 and LED_COUNT to 74, then verify and upload the sketch.

This should display some colorful animations on the matrices. Fancy!

## HuskyLens

The HuskyLens is a very easy-to-use AI camera. It has an on-board mini computer to do all the computations, and a built-in screen to provide real-time feedback.

If you want to ensure the best performance, you can update the firmware of the HuskyLens by connecting the module to your PC with a micro-USB cable, and following the steps on the [HuskyLens wiki](https://wiki.dfrobot.com/HUSKYLENS_V1.0_SKU_SEN0305_SEN0336#target_5). However, this is not required and this tutorial should work fine with the out-of-the-box version.

As the HuskyLens uses a different connector, we can’t use the standard Grove cable for this one. Instead, use the special cable to connect it to any I2C port on the Grove shield.

Once the HuskyLens is connected, it should automatically turn on and show the live camera feed on the built-in display. There are 2 buttons on the HuskyLens:
* The normal push button is for learning. Point the camera at a face/object, click the button, and the HuskyLens will ‘remember’ that face/object. Pressing it again will forget it. (In normal operations only 1 face/object can be learnt at any given time. If you want to identify more, please refer to the guide below)
* The dial button is for selecting different functions. Dial to the left/right to switch between face, object, line, etc. detection. Press the dial to change settings. For now, we’ll not touch any settings and just leave it at ‘face detection’

In order to make Arduino talk with the HuskyLens, we will need to install a library. Since the library isn’t available in Arduino’s built-in library manager, we have to install it manually.

To do this, download the following folder from Github: https://github.com/HuskyLens/HUSKYLENSArduino

You can click on the green ‘Code’ button and select ‘Download ZIP’. 

Unpack the zip, and copy only the ‘HUSKYLENS’ folder (we don’t need the .md files) to the Arduino/libraries directory on your PC/laptop. A restart of the Arduino IDE is needed to make it load in the library.  (In case it doesn’t work, you can also zip the HUSKYLENS folder and use Sketch->Include Library->Add .ZIP Library)

Run the example code 

(For more in-depth information of all the abilities and modes of the HuskyLens, the following resources may be helpful:)
* https://www.youtube.com/watch?v=E140gPLPz4A
* https://wiki.dfrobot.com/HUSKYLENS_V1.0_SKU_SEN0305_SEN0336#target_4

## Servo’s
