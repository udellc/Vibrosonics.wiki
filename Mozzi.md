

# What is This Library For?

[Mozzi](https://sensorium.github.io/Mozzi/) is the library used to construct and send the program's output to the hardware. In this case, this would be the audio signals being sent to the transducer. Mozzi provides a means for relatively simple creation, modification, and output of sine and cosine waves to play custom audio.

# How Does it Work?

### Constructing the Output

To begin creating custom audio output, one must first emulate a sound wave. This can be accomplished by declaring an `Oscil` object, which can then be loaded with a wave table. A wave table is simply an array of integer values that represent the amplitude data of a wave. They can be thought of as the Y-values of a sinusoidal wave plotted on an X/Y graph. The array values cover a singular period of the wave, and there are a number of different preset tables for different wave shapes. Note that the values in these tables range from -127 to 127, meaning that the volume of a generated wave is limited to this range. This is important to keep in mind for later on.

For this program, basic sine wave tables are used. The declaration of a basic `Oscil` object named `aSin1` containing a sine wave looks like this: 

`Oscil <SIN2048_NUM_CELLS, AUDIO_RATE> aSin1(SIN2048_DATA);`

The `Oscil` object class has some useful methods for modifying and accessing wave properties. Of particular helpfulness in this project is the `setFreq()` function, which allows for modifying the frequency of an emulated wave. For instance,

`aSin1.setFreq(50);`

would change the table values in `aSin1` to reflect a wave with a frequency of 50Hz, changing it from the table default of 440Hz and into a frequency much more suitable for creating vibrations.

The other important method used is the `next()` function, which allows for traversing to and mutating the next indexed value in the `Oscil` wave table. This is used to modify amplitude/volume levels at a particular table index. Overall volume adjustment of a wave is accomplished by repeatedly modifying these values using `next()` in the program loop.

### New Program Flow

It is important to note that Mozzi changes the standard control flow of an Arduino program from its default two `setup()` and `loop()` functions by functionally splitting `loop()` into two related loops. These two new functions are `updateControl()` and `updateAudio()`. Thus, the Mozzi `audioHook()` function will be the only remaining piece of code in `loop()`.`audioHook()` is effectively a wrapper for Mozzi's own two loop functions as well as its implicit functions responsible for output to the hardware.

The purpose of utilizing these two loops rather than one is to spread the labor when it comes to modifying `Oscil` amplitude values using `next()`. Mozzi functions by repeatedly filling a ring buffer at a very fast `AUDIO_RATE` of over 16000hz. 
