This page is intended to give a higher-level overview of the program flow and key-steps in the project code.

# Something to Note

Because the direction of the project appears to be shifting towards an implementation that purposely moves away from Mozzi for more efficient code, understanding the Mozzi implementation in-depth may not be completely necessary unless work is intended to be done on this program.

# Digital Audio Processing Values:

The sampling rate is currently set to 10000Hz for calculation simplicity with regards to time and to ensure frequencies of at last up to 4096Hz can be accurately recorded. With the assigned window size of 128, this ends up with bins with a frequency range of approximately 78-79Hz each.

More info on the specifics of the window size are given later on this page.

# General Program Functionality

This section describes at a very high level what the program is accomplishing. Keep in mind that the actual logical flow of the program differs somewhat from the more intuitive order presented below and some steps related to fine-tuning are missing. But, this is effectively how audio data is pipelined through the program.

After initializing necessary values in `setup()`:

1. **Sampling:** The program listens for audio signal input, and then fills the window array `vReal[]` with data. Some filtering is applied to discard garbage inputs.
2. **FFT calculations:** Fast Fourier Transform functions from the ArduinoFFT library are applied to the window to convert the raw time domain amplitude data to a set of frequency bins. This is in preparation for further analysis.
3. **Analysis:** An "breadslicer" algorithm scans through the FFT bins in the recorded window. The breadslicer is essentially a set number (given by DEFAULT_NUM_WAVES) of "slices," a.k.a Mozzi output waveforms, that will be added together to form the final carrier waveform and outputted audio signal. These slices each represent a different frequency component of the output (e.g. slice 0 might be 12Hz, slice 1 25Hz, slice 2 42Hz, and so on). The the frequency bins are associated to a particular slice based on their relative frequency range to that of the slices. For instance, a bin with a low frequency range, such as 350Hz, will be associated with a lower slice. Something like 4000Hz would likely go to the highest slice. The specific numbers depend on chosen options/math in the implementation. For each slice, the amplitude value of every bin associated with it (that is above a certain amplitude threshold) is averaged and used in the next step.
5. **Mapping to the output waves:** The average amplitude values for each slice are placed in an `amplitudeGains[]` array, whose indexes each correspond to a slice. These values are then used to modify the amplitudes of their respective output waveforms/slices, with some tuning involved.
6. **Additive synthesis and output:** The output waveforms are added together into a singular carrier wave, and that wave is output as an audio signal to the transducer.

Something to note on step 3: To be more specific about the frequency bins, the bins are actually also cut up into an identical number of "slices" during setup, with each slice containing a number of bins that represent a larger frequency range. Where the frequency of an audio signal falls within these slices of bins determines which output waveform/slice it is associated with. Also, recall that pitch scales logarithmically, so the frequency bin slices for higher pitches will contain a larger number of bins. This is why these the bounds of each slice are set along a mathematical curve in the program rather than scaling linearly. 

<p align="center">
  <img src="https://github.com/udellc/Vibrosonics/assets/63334472/c5ec4b1e-25b7-46ac-ac7b-51c65a3a61af">
</p>

The above image illustrates the raw concept of the breadslicer. Do remember that, as stated earlier, groups of frequency bins are generally associated with any given slice, not just one. Additionally, the numbers used for the sake of example, so they are not necessarily completely accurate to what may occur in the program.



# Program Flow

After running through `setup()` and going into the `audioHook()` contained in the default Arduino `loop()`, the program can effectively be thought of as running two nearly concurrent loops: `updateControl()` and `updateAudio()`. All non-initialization related code is run in those two loops, and the vast majority of it is in the former.

<p align="center">
  <img src="https://github.com/udellc/Vibrosonics/assets/63334472/b601e0f7-219c-4b92-8df9-fcc46b90b615">
</p>

## updateControl()

* The purpose of this loop is to contain the all code that modifies the amplitude multipliers and frequency for every additive synthesis component (output waveforms/slices) in `updateAudio()` that constitute the final carrier wave.

* Therefore, the inside of this loop is where nearly all of the code is run. Steps 1-5 of the overview and more all take place in this loop. Hence, it is significantly more costly than `updateAudio()`, and so it runs at a frequency defined by `CONTROL_RATE` at 64Hz, which is significantly lower than the 32768Hz of `updateAudio()`.

* The aforementioned steps do not all occur sequentially in a single iteration of the loop, however. Only some functions are run during each walk through the loop. Which functions get called are determined by the current state of the `nextProcess` integer, which gets incremented every time `updateControl()` runs. This is done because an `updateControl()` loop iteration must finish running within a certain amount of time in order to prevent audio bugs, meaning that doing all processes in a single loop would take too long. Therefore, `updateControl()` is divided into different sets of functions calls based on the value of `nextProcess` to ensure each iteration of the loop finishes within the permissible time. The table below can be consulted for a rundown of states.

| `nextProcess` state | Code Executed | Brief Explanation |
|---------------------|---------------|-------------------|
| < numProcessForSampling<img width=40/> |  `recordSample()` called | `updateControl()` loops will fill the next window until it is full, at which point the next state is reached. |
| == numTotalProcesses - 2 | `FFT.DCRemoval()`, `FFT.Windowing` called | Preparing for FFT calculations.|
| == numTotalProcesses - 1 | `FFT.Compute()`, `FFT.ComplexToMagnitude`, `breadslicer()`, `frequencyMaxAmplitudeDelta()` called | Performing FFT calculations to reach frequency bin-amplitude array. Associates bins with slices. Calculates average amplitude for each slice. Finds largest amplitude change from last window to current window for transient amplitude handling.|
| == FADE_RATE - 1 | `mapFreqAmplitudes()` called | Maps the average amplitudes to the output waveforms/slices.|
| N/A | `smoothenTransition()` called | Runs on every loop. Smoothing function to reduce clicking noises from large sudden amplitude changes in the output.|

Eventually, `nextProcess` is reset through these lines:

```
if (updateCount >= CONTROL_RATE) {
    updateCount = 0;
    audioSamplingSessionsCount = 0;
  }

if ((updateCount == 0 || updateCount == sampleTime - 1) && updateCount != CONTROL_RATE - 1) { nextProcess = 0; }
```
### The Math and Implications Behind `CONTROL_RATE`

Unfortunately, setting `CONTROL_RATE` is not completely straightforward. A working `CONTROL_RATE` value (e.g. one that does not produce audio glitches) is mathematically is tied to both `SAMPLE_RATE` and the `FFT_WINDOW_SIZE`, as can be seen in the code snippet below. In the current iteration of the code, these values are tuned as high as they can go without causing audio glitches.

```
#define SAMPLES_PER_SEC 32  // The number of FFT transforms done per second, this MUST be a power of 2. A higher value results in a higher frequency resolution but also increases delay

...
#define FFT_WINDOW_SIZE int(pow(2, 12 - log(SAMPLES_PER_SEC) / log(2))) // the FFT window size and number of audio samples for ideal performance, this MUST be a power of 2
                                                                        // 2^(12 - log_base2(SAMPLES_PER_SEC)) = 64 for 64/s, 128 for 32/s, 256 for 16/s, 512 for 8/s

#define CONTROL_RATE int(pow(2, 5 + log(SAMPLES_PER_SEC) / log(2))) // Update control cycles per second for ideal performance, this MUST be a power of 2
                                                                    // 2^(5 + log_base2(SAMPLES_PER_SEC)) = 2048 for 64/s, 1024 for 32/s, 512 for 16/s, 256 for 8/s
```

Because `updateControl()` is on a strict timer and contains the FFT analysis functions, these other two FFT-related variables have an impact on how high the `CONTROL_RATE` can be. A larger window size will obviously take longer to fill, and a higher sampling rate will create more FFT calculations to process, which also takes up more time. One should keep these relationships in mind when adjusting any of these values.

Below is what is written in a block comment at the top of the main [Vibrosonics.ino](https://github.com/udellc/Vibrosonics/blob/main/Source%20code/Vibrosonics/Vibrosonics.ino) file. It contains more detailed math on how the `nextProcess` states were chosen. explained immediately above. It's important to understand when working with this file, so it will be included on this page as well.


* This code uses the Mozzi library for audio synthesis, and it needs to have control over when certain processes are done, to consistently call updateAudio() @AUDIO_RATE times per second, which is done to fill the circular audio output buffer. 

* For now, to fill the audio input buffer which is the size of @FFT_WIN_SIZE) this is using mozziAnalogRead() - similar to analogRead() but synced with Mozzi library. 

* To do this without causing any timing issues and/or major audio glitches, all of audio input, fft analysis, signal processing, as well as modifications to the frequencies and amplitudes to synthesize, are completed in updateControl() - a function called by Mozzi @CONTROL_RATE times per second. 

* We need to ensure that all of these functions execution time is within @UPDATE_TIME = (1000000 / @CONTROL_RATE) microseconds to ensure that updateAudio() and updateControl() calls are consistent.

  #### To ensure this, each updateControl() call is dedicated to a certain process that are divided into three phases:
 
1. **The audio sampling phase** - done however many times needed to fill the audio input buffer recordSample(int), where int is how many samples to record per updateControl() call, calculated by dividing @UPDATE_TIME by (@FFT_WINDOW_SIZE * @sampleDelayTime). Moves onto the next process when input buffer is full.

2. **Phase A of FFT** - calls the most process intensive functions of FFT, which is the Windowing() function, but DCRemoval() is called before Windowing() since it needs to be done before and execution time of DCRemoval() is very low (around 30 microseconds). Moves onto the next process when input buffer is full.

3. **Phase B of FFT and signal processing** - calls the remaining FFT functions FFTCompute() and ComplexToMagnitude(). We're also dedicating this phase to signal processing involving the output generated by the previous phases such as the breadslicer() and frequencyMaxAmplitudeDelta().

4. Along with all these phases and for every updateControl() call, the smoothTranstion() function is also called, this is a simple linear or curve based smoothing algorithm that uses pre-calculated values to smoothly transition amplitudes between the previous and next amplitudes this helps reduce audio glitches regarding sudden amplitude transitions, the number of smoothing steps is (@CONTROL_RATE / @SAMPLES_PER_SEC). The frequencies of the sine waves are changed whenever the fade counter is 0, for the set of waves that have an amplitude of 0."

## updateAudio()

This function is small and runs at the extremely fast 32768Hz. It is responsible for constantly sending info to the ring buffer which sends output data to the hardware.

```
AudioOutput_t updateAudio() {
  long longCarrierLeft = 0;    // stores the carrier wave for the left channel


  for (int i = 0; i < numWaves; i++) {
    // summing sine waves into a "long" carrier wave
    longCarrierLeft += amplitudeGains[i] * aSinL[i].next();

  }
  // bit shift down to appropriate range (0-255)
  return MonoOutput::from8Bit(int8_t(longCarrierLeft >> 8));

}
```

Functionally, all it's doing is adding together the output waveforms/slices to form a single carrier wave with all the sound characteristics of its components (a.k.a additive synthesis). Then, it does a sanity check with `from8Bit()` to make sure the final value is within the proper range of 0-255, and then returns it to the implicit Mozzi ring buffer.