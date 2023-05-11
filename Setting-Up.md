This page is intended to assist with the software side of setting up a development environment to work on Vibrosonics.

Adafruit already has [some instructions](https://learn.adafruit.com/adafruit-huzzah32-esp32-feather/using-with-arduino-ide) on how to get started with using the Arduino IDE to program onto the ESP32 as part of their documentation. You may choose to follow this, or the steps consolidated below, which are essentially the same.

# ESP32 Drivers

You will need the CP2104 USB driver, which can be downloaded [here](https://www.silabs.com/developers/usb-to-uart-bridge-vcp-drivers?tab=downloads) (you may need to enable pop-ups). Download the **non**-universal windows drivers for a clickable executable.

# Arduino IDE

### IDE Set Up

Download the [Arduino IDE](https://www.arduino.cc/en/software) and install it.

Unfortunately, the platform package for the ESP32 is not native to Arduino. To install it, go to:

*File -> Preferences*

and under settings, there is an option for "Additional boards manager URLs." Copy and paste the following link into the text box:

https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
(If the link stops working at some point in the future, check [here](https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html) to see if it's potentially changed.)

<p align="center">
  <img width="795" height="512" src="https://user-images.githubusercontent.com/63334472/232575707-e092cc20-a759-4c08-8b6a-93aca10cacc3.png">
</p>

Next, go to:

*Tools -> Board -> Board Manager*

and search for ESP32 in the boards sidebar that should pop up. Download the package from Expressif Systems that should now be there. Restart Arduino IDE.



Now, under:

*Tools -> Board*

there should be an ESP32 dropdown menu. Select "Adafruit ESP32 Feather" from the list.


Your ESP32 Feather board should be detectable on a port by now when it is plugged in. Go under:

*Tools -> Port*

and select the port the ESP32 is plugged into. Congratulations, the environment is close to fully set up!

## Library Installation

The external libraries necessary for this project are [ArduinoFFT](https://github.com/kosme/arduinoFFT) and [Mozzi](https://sensorium.github.io/Mozzi/). However, some of the library files have been modified for the purposes of this project.

To install the libraries manually, first download their releases off of their respective github pages. Drag your downloads into your:

*~\Arduino\Libraries*

folder, and then extract them.

Now, use your favorite text editor (*very* preferably with a find and replace all function) to edit the following files as such:

- In *~\arduinoFFT\src\arduinoFFT.h* and  *~\arduinoFFT\src\arduinoFFT.cpp*, find all instances of `double` and replace them with `float`. Processing power overhead was a potential concern in the project, so this was done for efficiency reasons.

- **Optional step for developing stereo output, as of the time of writing, this is not needed**: In *~\Mozzi-master\audio_config.h*, comment #define AUDIO_CHANNELS MONO, and un-comment #define AUDIO_CHANNELS STEREO to match the image below. This is to allow for control of the output of both stereo audio channels in the program.
<p align="center">

  <img width="597" height="80" src="https://user-images.githubusercontent.com/63334472/232584039-59d92d84-159a-42ba-ab8c-2f4c17b05f1d.png">
</p>


## IDE Use
Using the Arduino IDE is fairly simple. It is similar to most other software IDEs, except that this one allows for flashing (uploading your code to) the plugged-in hardware.

- Clicking the check-mark button in the upper-left pressing CONTROL + R will compile the code.
- Clicking the right-facing arrow button in the upper-left or pressing CONTROL + U will both compile the code and flash it to the hardware.

<p align="center">
  <img src="https://user-images.githubusercontent.com/63334472/234099092-b2be5439-e544-4384-8f8c-de9c07dc6d5b.png">
</p>



