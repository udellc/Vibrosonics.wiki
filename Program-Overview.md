This page is intended to give a higher-level overview of the program flow and key-steps in the project code.

# General Program Functionality

This section describes at a very high level what the processes that the program is executing. Keep in mind that the actual logical flow of the program differs somewhat from the more intuitive order presented below.

1. The program listens for audio signal input, and fills the window array with data. Some filtering is applied to discard garbage inputs.
2. Fast Fourier Transforms are performed on the window to convert the raw time domain amplitude data to a frequency domain. This is in preparation for further analysis.
3. An algorithm searches for major amplitude peaks in the FFT data. 
4. The frequencies at which the major peaks occur and amplitude numbers are noted.
5.

# Program Flow

After running through `setup()` and going into the `audioHook()` contained in the Arduino `loop()`, the program can effectively be thought of as running two nearly concurrent loops: updateControl() and updateAudio().

## updateControl()

* Inside of this loop is where nearly all of the code is run. Reading in an audio signal, applying FFT calculations, identifying major frequency components of the input signal, amplitude smoothing, and mapping the volume-frequency pairs to output values all occur at different steps of this loop.