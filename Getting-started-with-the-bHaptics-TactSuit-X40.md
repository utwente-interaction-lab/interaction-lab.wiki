# bHaptics: TactSuit X40

![](https://github.com/utwente-interaction-lab/interaction-lab/blob/master/wiki%20images/haptics/Tactsuit_Front.png)
![](https://github.com/utwente-interaction-lab/interaction-lab/blob/master/wiki%20images/haptics/Tactsuit_Back.png)

## Introduction

BHaptics Tactsuit X40 is a wireless wearable haptic vest with 40 individually controllable vibrotactile motors along the front (20 motors) and back (20 motors) of your torso. It is useful for immersion in games for PC, VR, mobile and consoles. The device fully integrates into the game and provides positional haptic feedback as well as other unique haptic patterns for each in-game action. Tactsuit X40 connects to almost all bluetooth devices and can also be connected via an audio cable to enjoy haptics based on sound effects and music. Tactsuit X40 can be adjusted with side and shoulder straps. It also contains a detachable mesh lining which can be cleaned after multiple uses.

The suit connects to a PC and mobile using bHaptics Player. You can control the play mode (In-game/Music), haptic intensity, visualization, and access to the bHaptics portal. bHaptics portal contains configurations for games such as Superhot, CS:GO, VR Chat, Half Life Alyx, and many more. You can also design custom interactions using bHaptics studio and designer, or by installing the SDKs (see [support](https://www.bhaptics.com/support/developers))

![](https://github.com/utwente-interaction-lab/interaction-lab/blob/master/wiki%20images/haptics/Tactsuit_Motors.png)

## Technical Specs

#### Interaction
Controllability: Adjustable vibration intensity, patterns, front/back activation
Haptic point: 40 ERM motors with individual control through bHaptics studio/designer
Haptic type: In-game vibrotactile, audio-based haptics

#### Connectivity 
Compatibility : PC, Mobile, console, standalone VR
Modes: Bluetooth 4.0 (BLE), 3.5mm audio jack

#### Battery
Battery: Lithium-ion rechargeable, 9800 mAh, 3.63 V, 35.574 Wh
Battery Life: 18 hrs (when all motors operate for 1s every 10s at max intensity)
Charging: 5hrs with 5V 2A

#### Physical Aspects 
Weight: 1.7kg / 3.7lbs
Body circumference: 25”-50”
Length: 22.5”-24”

#### Compatible headset types:
HP Reverb G2, HTC Vive, HTC Vive Cosmos Elite, HTC VIVE Focus 3, HTC Vive Focus Plus, HTC Vive Pro / Eye, HTC VIVE Pro 2, HTC Vive Cosmos, Oculus Quest, Oculus Quest 2, Oculus Rift S, Pico Neo 2 / Eye, Pimax 5K Plus / Super / XR, Pimax 8K Plus / X, PSVR, Valve Index

#### More 
Mesh Lining is detachable and washable


## In the Box

- 1 x bHaptics TactSuit X40 + Mesh Lining
- 1 x Bluetooth dongle
- 1 x USB-C charging cable
- 1 x User manual & Warranty

Additional components needed (only for wired audio-haptics)
- 1 x Audio cable
- 1 x Y-jack


## How to Get it Started

For initializing the suit for the first time, plug in the charger to bring it out of sleep mode.

#### Powering on/off the suit
Push the power button at the back. The LED indicator will flash yellow in 3 stages. Once it turns blue, the suit is ready for pairing.
Suit automatically turns off after 3 mins if unpaired.
To manually power off, hold the power button for 3 seconds. Lights will turn off in 3 stages.

#### PC setup

1. Turn on the suit and pair via bluetooth in Windows settings.

2. If using bluetooth dongle,
- Insert the dongle into a USB port on your PC. Drivers will be automatically installed.
- If you have previously installed other Bluetooth drivers, open Device Manager > Bluetooth on Windows, and disable all previously installed Bluetooth drivers except ‘Generic Bluetooth Radio’, ‘Bluetooth Enumerator’, ‘Bluetooth LE enumerator.’
- In this case, do not try pairing on Windows settings.

3. bHaptics Player
- Install and run bHaptics Player (see [downloads](https://www.bhaptics.com/support/download))
- Right-click on the blinking device and click “Pair”.
- If the device doesn’t show, it means bluetooth is not set up properly. Reset the connection and try again.

4. bHaptics Portal
- Click on the gamepad icon. It opens up the portal.
- Click on the game you want to play and install the configuration.
- Some games will require mod tool installation. You can find the guide by clicking “i” icon from each game page.


**Console and mobile** (Y-jack, audio cable and wired headphones needed)
1. Can be set up only using wired audio haptics.
2. Connect a Y-jack into the phone/console/controller. Plug your headphones into one port and connect an audio cable from the Y-jack to the Tactsuit.
3. To configure haptic settings, install bHaptics Player app on your smartphone.
4. Turn on the suit.
5. Pair your phone to the suit using the Player app without removing audio connection.
6. Tap “Audio-to-Haptic” from the bottom menu.

![](https://github.com/utwente-interaction-lab/interaction-lab/blob/master/wiki%20images/haptics/Tactsuit_Connectivity.png)

**VR setup** available for Steam VR and Meta Quest (see [setup](https://www.bhaptics.com/support/setup))

The LED indicators at the back have various modes, each with a specific meaning. See [manual](https://www.bhaptics.com/docs/manuals/TactsuitX_Manual_Rev.6.3.pdf) page 8


## Developer Options

**SDK**  
The SDK contains a big library of haptic effects. SDKs are available for - Unity, Unreal, C++, C#, Python, Javascript, Android. See installation steps for each at [SDK](https://www.bhaptics.com/support/developers).

**bHaptics Designer**  
bHaptics Designer is a web-based haptic feedback designer. It can be used to create and integrate custom haptic patterns into your content. All you need to do is simply click and drag between feedback points. This tool will help you minimize development time and effort significantly. See [designer tutorial](https://www.youtube.com/watch?v=Pyq9GHdchzc). Needs login.

**bHaptics Studio**  
bHaptics Studio is geared towards audio-based haptics. You can create or edit the profile by selecting the range of frequencies, threshold and activation area of the vest to feel the sound. Needs login. See [studio tutorial](https://youtu.be/W2eMnOoI7o0)

## Useful Links and Documents

**Documents**
- Tactsuit manual: https://www.bhaptics.com/docs/manuals/TactsuitX_Manual_Rev.6.3.pdf
- bHaptics downloads: https://www.bhaptics.com/support/download
- bHaptics SDK: https://www.bhaptics.com/support/developers
- Tactsuit setup: https://www.bhaptics.com/support/setup

**Videos**
- Overview by bHaptics: https://youtu.be/0PBbQLPwyd4
- Review by a user: https://youtu.be/XHbyixqe_tI
- bHaptics Designer Tutorial: https://youtu.be/Pyq9GHdchzc
- bHaptics Studio Tutorial: https://youtu.be/W2eMnOoI7o0
