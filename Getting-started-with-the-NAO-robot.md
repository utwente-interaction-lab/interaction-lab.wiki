<img width="200px" align="right" src="/utwente-interaction-lab/interaction-lab/wiki/images/nao/nao.png">

# Getting started with the NAO robot

NAO is a small humanoid robot, often used in commercial and educational settings. It has a lot of degrees of freedom in its body and limbs, making it ideal for complex animations and gestures. Although its face cannot display facial expressions, people have had some success using body poses, gaze, eye colours to convey emotions and robot states.

The NAO robot is programmed through a graphical editor "Choregraphe", which also includes a built in virtual version of the robot. The main developer website by [Aldebaran](http://doc.aldebaran.com/2-8/home_nao.html) and [Softbanks](https://developer.softbankrobotics.com/nao6) contains a wealth of information on using and programming the robot. Here, we focus on the basics to get you started with your own project.

# Installing Choregraphe

Go to the main documentation page for NAO and go to the download page for your operating system: [https://developer.softbankrobotics.com/nao6](https://developer.softbankrobotics.com/nao6)

[[images/nao/download.png]]

Scroll down and download the latest Choregraphe Setup (2.8.x)

[[images/nao/download-2.png]]

Install the downloaded file (the default settings should be fine). You may see images of other robots like Pepper being used during the installation process, this is normal.

[[images/nao/installation.png]]

Launch Choregraphe after installation. You may get several popups from your firewall, make sure you allow all programs access on the network (e.g. qilaunch.exe, naoqi.exe, choregraphe-bin.exe)

[[images/nao/firewall.png]]

If you are not connected to a real, physical NAO robot, you may get a connection error. Just click OK to ignore this for now.

[[images/nao/connection-error.png]]

# Working with Choregraphe

Choregraphe is a visual flow-diagram editor. You program your robot by linking together a series of action boxes to form the logic of your interaction.

During corona times, working with a physical NAO is not possible. Instead, you can use the built-in virtual NAO.
There are some limitations you must keep in mind when using the virtual NAO:

- It can not be easily distributed as part of an online experiment, instead you should create interactive videos and distribute them to your participants or users (for example, using [H5P](https://h5p.org/) software).
- It does not support speech synthesis. Instead, you can use an external text-to-speech engine to generate speech audio files, and edit this into your interactive video (for example, [Google text-to-speech](https://cloud.google.com/text-to-speech) or [Amazon Polly](https://console.aws.amazon.com/polly) to name a few)
- It (obviously) does not support any sensors like touch, or microphones for speech recognition. If doing a live interaction with the virtual robot, you can fake the sensor input by directly remote controlling the robot's responses. Or in the case of an interactive video, you can offer the user multiple-choice selections for providing user input.

When Choregraphe has started, you will see an empty project.

[[images/nao/new-project.png]]

First, we need to configure to use a virtual NAO robot, instead of the default Pepper. Go to `Edit -> Preferences` in the menu bar and click on tab `Virtual Robot` and select `NAO H25 (V6)` and press OK. Press OK again if you are asked to restart the robot.

[[images/nao/select-virtual-robot.png]]

Click on `Connection -> Connect to virtual robot` from the menu bar. You should now see a virtual version of the NAO appear in the Choregraphe editor.

[[images/nao/connect-virtual.png]]
[[images/nao/connected.png]]

Make your first program by letting NAO dance. First, in the `Box libraries` area, navigate to `Entertainment -> Dances -> NAO` and drag the `Disco` dance to the main editor canvas. It now appears as an action box that you can use in the flow of your program.

[[images/nao/add-dance.png]]

Then you must connect this action box to the flow of the program, by connecting its `onStart` trigger to the main `onStart`. Do this by dragging a line from the top-left play icon in the main editing canvas to the play icon in the Disco action.

[[images/nao/connect-dance.png]]

Now play your script by pressing the play button in the main toolbar or by pressing F5. You should see the virtual robot performing a dance.

[[images/nao/play.png]]
[[images/nao/dancing.png]]
[[images/nao/dancing.gif]]

# Next steps

Head over to the [official documentation](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/choregraphe-suite) for more details on [moving the robot's joints](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/choregraphe-suite/main-panels/robot-view) and [creating and editing animations](https://developer.softbankrobotics.com/nao6/naoqi-developer-guide/choregraphe-suite/mastering-movements).

While editing animations it may help to turn `autonomous life` off.

[[images/nao/autonomous-life.png]]

