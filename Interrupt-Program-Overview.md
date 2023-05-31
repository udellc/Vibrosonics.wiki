This page is intended give a high level overview of the interrupt iteration of the Vibrosonics program.

# Digital Audio Processing Values

The sampling frequency, or `SAMPLING_FREQ` is set to 8192. The microcontroller appeared to struggle beyond 10000Hz, so this is brought to its highest value that is a power of 2 while remaining below 10000 for calculation efficiency and general extra processing headroom that comes with a lower sample rate.

The window size is 256. The larger window size is afforded in this version when compared to the Mozzi implementation due to more free processing power, and this grants more precise frequency bins with a range of 16Hz per bin.

# Program Flow
<p align="center">
  <img src="https://github.com/udellc/Vibrosonics/assets/63334472/5095dfff-c760-41ad-a878-48433984f229">
</p>


In contrast to the Mozzi implementation, the flow of this program is very simple and easy to follow. The program operates on an timer-driven interrupt that corresponds with how long it takes to fill the audio signal input buffer with audio data. When the interrupt occurs, indicating the audio buffer is full, every important process is then consecutively called within the main `loop()`, as can be seen above.

1. The `vReal[]` array is populated with new amplitude data, and the prior `vReal[]` array values are saved for amplitude smoothing purposes later on.
2. All `arduinoFFT()` library functions take place. The DC component of `vReal[]` is removed, a Hamming windowing function is applied to `vReal[]`, the FFT is computed, and then the results are turned into amplitude values. The first half of `vReal[]` now frequency bin and amplitude pairs and analysis is ready to begin.
3. The `vReal[]` amplitude values are weighed using the `vReal[]` amplitude values from the previous window to prevent sharp amplitude changes that could cause audio glitches.
4. Breadslicer calculations take place and split the `vReal[]` frequency bins into slices using a logarithmic curve, which increases the number of bins as the frequency rises.
5. The average amplitude values for each slice of frequency bins are mapped to their respective output waves, causing the waves to take on the input's relative volume properties.
6. Audio is output (not quite working as of writing).
7. repeat!