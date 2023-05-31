This page is intended to give an explanation on the fundamentals of using and understanding the Mozzi library.

# Something to Note

Because the new direction of the project appears to heavily favor moving away from the use of Mozzi to synthesize and output sound, it may not be necessary to learn about Mozzi in detail unless work is intended to be done on the Mozzi implementation of the Vibrosonics program.

# What is This Library For?

[Mozzi](https://sensorium.github.io/Mozzi/) is the library used to construct and send the program's output to the hardware. In this case, this would be the audio signals being sent to the transducer. Mozzi provides a means for relatively simple creation, modification, and output of sine and cosine waves to play custom audio.

# How Does it Work?

### Constructing the Output

To begin creating custom audio output, one must first emulate a sound wave. This can be accomplished by declaring an `Oscil` object, which can then be loaded with a wave table. A wave table is simply an array of integer values that represent the amplitude data of a wave. They can be thought of as the Y-values of a sinusoidal wave plotted on an X/Y graph. As the program loops, each indexed array value becomes an output value, which is how the wave as a whole gets output over (a very short amount of) time. The array values cover a singular period of the wave, and there are a number of different preset tables for different wave shapes. It may be helpful to remember that the values in these tables range from -127 to 127 by default.

For this program, basic sine wave tables are used. The declaration of a basic `Oscil` object named `aSin1` containing a sine wave looks like this: 

`Oscil <SIN2048_NUM_CELLS, AUDIO_RATE> aSin1(SIN2048_DATA);`

The `Oscil` object class has some useful methods for modifying and accessing wave properties. Of particular helpfulness in this project is the `setFreq()` function, which allows for modifying the frequency of an emulated wave. For instance,

`aSin1.setFreq(50);`

would alter the table values in `aSin1` to reflect a wave with a frequency of 50Hz, changing it from the table default of 440Hz and into a frequency much more suitable for creating vibrations.

The other important method used is the `.next()` function, which simply returns the next value in the `Oscil` wave table. This is used to modify amplitude/volume levels for the output. The volume adjustment of the output wave in our program is accomplished by repeatedly doing arithmetic using these values accessed through `.next()` in the program loop. For example,

`carrier = 2 * aSin1.next();`

is a line of code wherein the carrier (output) wave amplitude value for this loop cycle would be equal to the result of `aSin1`'s next index value multiplied by two. Note that the maximum allowed amplitude value in this library is 255. When this limit is exceeded, it is necessary to use right bit-shifting (and not normal division, as will be explained later) to keep the result within the acceptable range while maintaining the shape of the wave. This is a common occurrence in this project as the the carrier wave used in the Vibrosonics code is going to consist of several waves added together (a process called additive synthesis), an example of which can be seen below.


`carrier = (amplitudeMultiplier1 * wave1.next()) + (amplitudeMultiplier2 * wave2.next()) + ...`


### New Program Flow

It is important to note that Mozzi changes the standard control flow of an Arduino program from its default two `setup()` and `loop()` functions by functionally splitting `loop()` into two separate-but-related loops. These two new loops are functions called `updateControl()` and `updateAudio()`. As a result, the Mozzi `audioHook()` function will be the only remaining piece of code in the typical arduino `loop()` function.`audioHook()` is effectively a wrapper for Mozzi's `updateAudio()` loop and its implicit functions responsible for output to the hardware.

The purpose of utilizing these two loops rather than one is to spread the labor when it comes to calculating `Oscil` amplitude values using `.next()`. Mozzi outputs audio signal data by repeatedly filling a ring buffer at a very fast `AUDIO_RATE` of over 32000hz. This data in question is the return value of `updateAudio()`. The second loop of `updateControl()` runs at a much slower `CONTROL_RATE` for heavier control code that would be infeasible to place in `updateAudio()` due to hardware limitations. 
 
![image](https://user-images.githubusercontent.com/63334472/232298623-fca37124-9029-4c30-a30e-139a820a0eca.png)

## updateControl()
* Runs at `CONTROL_RATE` times per second. This should be a power of 2 for calculation simplicity and therefore processing efficiency.
* This loop should contain anything that makes active modifications to the variables used to calculate the output wave values in `updateAudio()`. This is going to be most of the code.
* A higher `CONTROL_RATE` will make the output more responsive, because the analysis will update the amplitude modifier values in `updateAudio()` more frequently. However, this costs additional processing power, and if set too high, will cause audio glitches. `updateControl()` must complete within a certain amount of time to prevent audio glitches.
* In the case of this particular project, this includes: taking audio samples, FFT calculations, and all the analysis used to determine what kind of vibrations to output. `updateControl()` handles all the code responsible for modifying the amplitude multiplier numbers used in `updateAudio()` to calculate the output.

## updateAudio()
* Runs at `AUDIO_RATE` times per second (default is 32768Hz on the ESP32).
* This loop should only contain the immediate variables and equations needed to perform math directly on the carrier/output wave due to how fast it runs. Otherwise, audio glitches may occur.
* In the case of this particular project, this loop takes the amplitude multiplier values spit out from all the analysis code in `updateControl()` and performs additive synthesis with them to reflect each major sound component in the single carrier/output wave, which is then output at the return statement.
* The return value of this loop comprises the output. This should be a value between 0 and 255, which is a measure of amplitude at that particular point in time.
* In order to keep the range between 0-255, bits are shifted to the left until the carrier wave's amplitude value is within those values. Bit shifting is highly preferable as opposed to division because of how much more efficient it is.

```
AudioOutput_t updateAudio() {
  long longCarrierLeft = 0;   

  for (int i = 0; i < numWaves; i++) {
    // summing sine waves into a "long" carrier wave
    longCarrierLeft += amplitudeGains[i] * aSinL[i].next();
  }
  // bit shift down to appropriate range (0-255)
  return MonoOutput::from8Bit(int8_t(longCarrierLeft >> 8));
}
```

As can be seen in the code above, `updateAudio()` only contains the equations that are used to determine the value of the `longCarrierLeft` carrier wave. This involves multiplying each component wave by their respective amplitude multiplier determined from `updateControl()`, performing additive synthesis (a.k.a summing each component wave), and then using a bit shift function that performs right bit-shifts on `longCarrierLeft` until its amplitude value is within 255. The carrier value is then returned to be placed in the output buffer array to be output.