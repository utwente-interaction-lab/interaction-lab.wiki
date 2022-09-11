# Getting started with the Grove Arduino Kit

## What is Grove?

<img width="400px" align="right" src="/utwente-interaction-lab/interaction-lab/wiki/images/grovebot/messybreadboard_tidygrove.png">

Grove provides an easy way to connect sensors(components that can measure things) and actuators(components that produce movement/light/sound) to an Arduino microcontroller. Where the usual prototyping is done on breadboards, with messy wiring, Grove uses an uniform connection system so all modulus are plug-and-play. This means you don’t have to worry as much about connecting everything correctly, and can spend more time on ideation and implementation.

## 1. Installing the Arduino IDE

<img width="150px" align="right" src="/utwente-interaction-lab/interaction-lab/wiki/images/grovebot/arduino_logo.png">

_(If you already used Arduino before, feel free to skip steps 1 & 2)_

In order to be able to upload code to the Arduino, the Arduino IDE is needed.
You can install the latest version from https://www.arduino.cc/en/software.

You can find detailed instructions on how to install the IDE here for [MacOS](https://docs.arduino.cc/software/ide-v1/tutorials/macOS) and [Windows](https://docs.arduino.cc/software/ide-v1/tutorials/Windows)
(*The Windows-store version may cause some problems, so it’s recommended to install it from the website directly)

During the installation process, make sure to check all the boxes and give permission to install all drivers

## 2. Navigating the Arduino IDE

You can find a detailed explanation of the Arduino IDE [here](https://docs.arduino.cc/software/ide-v1/tutorials/arduino-ide-v1-basics)

To familiarize yourself with Arduino, please follow [this tutorial](https://create.arduino.cc/projecthub/yeshvanth_muniraj/getting-started-with-arduino-bcb879). It covers how to:
* Connect the Arduino
* Verify and upload sketches to the Arduino
* Run the ‘blink’ program

You don't have to be a master at Arduino coding for now, just the basics will suffice!

# Building GroveBot

Now that everything is set up, we can start building our first robot using Grove!

We’ll be recreating the example below, consisting of 2 hexagonal LED-matrices (eyes), 2 speakers with a MP3 module, a face-tracking camera and a touch-sensor.

The robot is based on the [EyePi](https://edwindertien.nl/animatronics/eyepi/)

[[images/grovebot/grovebot.gif]]


## MP3 Player/Touch sensor

<img width="300px" align="right" src="/utwente-interaction-lab/interaction-lab/wiki/images/grovebot/speakers_touch.jpeg">

* First, put the **_Grove shield_** onto the Arduino.
* Make sure the little VCC switch on the side is set to **_+5V_**
* Then, connect the **_Touch Sensor_** module to **_A0_** on the Grove shield.
* Then, connect the **_MP3 Module_** to **_D2_** on the Grove shield.
* Connect **_audio-jack_** of the speakers with the connector on the MP3 module.
* Connect the **_USB cable_** to any USB power source (Laptop, power brick, powerbank, etc.).
* We’ll still need some files to play. Put a few **_MP3 files_** onto the micro-SD card and put the micro-SD into the MP3 module. You can create your own audio files, by recording them yourself or using e.g. https://ttsmp3.com/. For simplicity we’ll just use [link to zip containing example MP3] for now.

* Next, we’ll need to install the Grove MP3 library. To do this, go to **_Sketch->Import Library->Manage Libraries_**. Search for **_‘Grove Serial MP3 Player V2.0’_** and click **_‘install’_**

Now run the following code:

```cpp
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

<img width="300px" align="right" src="/utwente-interaction-lab/interaction-lab/wiki/images/grovebot/ledmatrix.jpeg">

Next, connect the 2 **_hexagonal LED matrices_** to **_D3_** on the Grove shield. Since the LED matrices are built upon the WS2812B LEDs, commonly used in LED strips, we can **_chain together_** as many as we want, while only using one Grove connector.

Make sure that the signal from the Arduino goes to the connector marked as **_‘in’_** on the LED module, and goes out from the connector market as **_‘out’_**.

Next, we’ll need to install the Adafruit Neopixel library. To do this, go to **_Sketch->Import Library->Manage Libraries_**. Search for **_‘Adafruit NeoPixel’_** and click **_‘install’_**

We can make sure everything is connected properly by running the example code:

* Go to **_File->Examples->Adafruit NeoPixel->strandtest_**

* Change **_LED_PIN to 4_** and **_LED_COUNT to 74_**, then verify and upload the sketch.

This should display some colorful animations on the matrices. Fancy!

## HuskyLens

<img width="300px" align="right" src="/utwente-interaction-lab/interaction-lab/wiki/images/grovebot/husky.jpeg">

The HuskyLens is a very easy-to-use AI camera. It has an on-board mini computer to do all the computations, and a built-in screen to provide real-time feedback.

If you want to ensure the best performance, you can **_update the firmware_** of the HuskyLens by connecting the module to your PC with a micro-USB cable, and following the steps on the [HuskyLens wiki](https://wiki.dfrobot.com/HUSKYLENS_V1.0_SKU_SEN0305_SEN0336#target_5). However, this is **_not required_** and this tutorial should work fine with the out-of-the-box version.

As the HuskyLens uses a different connector, we can’t use the standard Grove cable for this one. Instead, use the **_special cable_** to connect it to any I2C port on the Grove shield. You can use some jumper wires to connect it to a normal grove cable as shown in the image. (red = VCC, black = GND, blue = SCL, green = SDA)

Once the HuskyLens is connected, it should automatically turn on and show the live camera feed on the built-in display. There are 2 buttons on the HuskyLens:
* **_The normal push button is for learning_**. Point the camera at a face/object, click the button, and the HuskyLens will ‘remember’ that face/object. Pressing it again will forget it. (In normal operations only 1 face/object can be learnt at any given time. If you want to identify more, please refer to the guide below)
* **_The dial button is for selecting different functions/settings_**. Dial to the left/right to switch between face, object, line, etc. detection.

In order to make Arduino talk with the HuskyLens, we will need to install a library. Since the library isn’t available in Arduino’s built-in library manager, we have to install it manually. To do this, download [the following folder from Github](https://github.com/HuskyLens/HUSKYLENSArduino). You can click on the green ‘Code’ button and select ‘Download ZIP’. 

Unpack the zip, and copy only the ‘HUSKYLENS’ folder (we don’t need the .md files) to the Arduino/libraries directory on your PC/laptop. A restart of the Arduino IDE is needed to make it load in the library.  (In case it doesn’t work, you can also zip the HUSKYLENS folder and use Sketch->Include Library->Add .ZIP Library)

Next, we'll have to set up the HuskyLens to talk over **_I2C_**. To do this, turn on the HuskyLens and dial to the right until you see **_'General Settings'_**. Click the dial to enter the settings. Then dial and select **_'Protocol Type'_** and then dial and select **_'I2C'_**. Make sure to also **_'Save&Return'_** to save your changes. After that, you can set it to **_'Face Tracking'_** again.

Now, run the example code in **_"File->Examples->HUSKYLENS->HUSKYLENS_I2C"_** and confirm that everything works

(For more in-depth information of all the abilities and modes of the HuskyLens, the following resources may be helpful:)
* https://www.youtube.com/watch?v=E140gPLPz4A
* https://wiki.dfrobot.com/HUSKYLENS_V1.0_SKU_SEN0305_SEN0336#target_4

## Servo’s

<img width="300px" align="right" src="/utwente-interaction-lab/interaction-lab/wiki/images/grovebot/servos.jpeg">

In order to move the head of the robot, we use 2 servo's in a pan/tilt configuration.

The provided servo's are the MG996R, and can rotate 180 degrees. Since they consume quite a bit of power, we cannot connect them directly to the Arduino. Instead, we need to power them sepperately. For this tutorial, we power them using **_a powerbank and a custom made connector_**. 
* Connect the servo's as shown in the image to **_D6_** of the Grove shield.

## Assembly
Now that we’ve connected and tested all components, we can build the robot!

If done correctly, the connections should be as follows:
* MP3 MODULE -> D2
* LED MATRIX -> D3
* SERVOS -> D6
* TOUCH SENSOR -> A0
* HUSKYLENS -> I2C

The head can be assembled from a piece of cardboard. Hexagonal holes are cut into the cardboard to press fit the eyes in. As an example I created a base from cardboard as well to place the touch sensor and huskylens on, but feel free to create your own creative solution for this.

# Upload the code
We’ve already done the hard work for you and written some code to make this robot come alive:

```
test
```

The code will take input from the HuskyLens, and use it to track people’s faces with the servo motors. It will also display different emotions and play sounds depending on the interactions.

Feel free to take a few minutes to play around with it. 
Also take a look at the code and try to understand what it’s doing. Code has been commented so should be understandable.

## Processing

<img width="300px" align="right" src="/utwente-interaction-lab/interaction-lab/wiki/images/grovebot/processing.png">

An Arduino is great at many things, but only has a fraction of the processing power of your PC. It would therefore be great if we could connect the Arduino to your PC to be able to code even more complex interactions like speech recognition, more complex image vision, internet-based remote interactions, etc.

Luckily, the Arduino can talk to your PC using the Serial protocol, which most coding languages provide. You can connect the Arduino to a Python sketch, NodeJS, C++, etc.

For this tutorial, we’ll connect the Arduino to Processing. The Processing IDE has many similarities with the Arduino IDE, so it should be intuitive to use.

You can download and install Processing [here](https://processing.org/download)

After downloading, run the following code. This will connect to the Arduino, and allow you to change the servo positions and emotion from a GUI

```processing
import processing.serial.*;  // Import the Processing Serial library

Serial port;

String[] emotions = {"NEUTRAL", "SUPRISED", "HAPPY", "ANGRY", "SAD"};  // Define the emotions
String selected_emotion = "NEUTRAL";

PVector servoPos = new PVector(500,500);

void setup(){
  size(1000, 1000);
  print(Serial.list());
  port = new Serial (this, Serial.list()[1], 115200); // Connect to the Arduino. Make sure to connect to the right port, for me it was [1]
}

void draw(){
  // Draw a nice GUI with buttons for emotions, and a circle we can move around to control the servos
  background(0);
  for (int i = 0; i < emotions.length; i++){
    noFill();
    stroke(255);
    strokeWeight(5);
    float button_x = map(i, 0, emotions.length, 0, width);
    float button_w = width / emotions.length;
    
    if (mouseX > button_x && mouseX < button_x + button_w && mouseY < 100) {
      fill(255, 100);
      if (mousePressed) selected_emotion = emotions[i];
    }
    if (selected_emotion == emotions[i]) fill(100, 255, 100, 100);
    rect(button_x, 0, button_w, 100);
    
    noStroke();
    textSize(24);
    fill(255);
    textAlign(CENTER, CENTER);
    text(emotions[i], map(i + 0.5, 0, emotions.length, 0, width), 50);
  }
  
  
  fill(255,0,0);
  
  ellipse(servoPos.x, servoPos.y, 20, 20);
  if (mousePressed && mouseY > 100){
    servoPos.set(constrain(mouseX, 0, width), constrain(mouseY, 100, height));
  }
  sendData();
  receiveData();
}

void sendData() {
  // Send the Data to the arduino in the format "123,abc,xyz,123,". We can send however many we like.
  String data = "" + int(map(servoPos.x, 0, width, 0, 180)) + "," + int(map(servoPos.y, 100, height, 0, 180)) + "," + selected_emotion + ",";
  port.write(data);
}

void receiveData() {
  // Receive data from the Arduino, currently the Arduino just sends back what it received
  int incomingData = 0;
  String read = "";
  while (port.available() > 0) {
    incomingData = port.read();
    if (char(incomingData) != '\n') {
      read += char(incomingData);
    }
  }
  
  if (read.length()>0) {
    println(read);
    // You can add your own stuff here if you need to obtain values from the Arduino
  }
}
```

## Further steps
Now that you have a working robot, it’s up to you to add, remove or change things. In the Grove kit, there are many other modules for you to experiment with.

Maybe add a microphone to make the robot respond to sounds, or add a Piezo buzzer to create robot beeps, or display text on the text display, or add the small servo motors to control eyebrows. The possibilities are endless!

You’re also welcome to completely change the form-factor of the robot. With some cardboard and tape you can create any weird robot shapes that you want!

For connecting new modules to the Arduino, Google is your best friend. Searching “Grove Arduino Sound Sensor tutorial” will give you many results on how to connect, install needed libraries, and provide some example code to get you started.
