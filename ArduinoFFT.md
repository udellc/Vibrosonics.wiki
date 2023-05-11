This page covers the usage of the ArduinoFFT library in the Vibrosonics program and how to work with its functions and output.

[ArduinoFFT](https://github.com/kosme/arduinoFFT) is the library used to perform fast Fourier transformations on the audio signal being received as input. The purpose of this library is described under the key concepts page.

# What Does it Do?

The ArduinoFFT library operates on two arrays essential to FFT processing: `vReal[]` and `vImag[]`.

`vReal[]`:
- Initially, this array contains the raw audio data that is read in. This array is a single audio window.
- After FFT calculations, this array contains the real components of the FFT calculation results, which is amplitude data at frequency indexes (e.g. the value at index 40 of `vReal[]` would be the amplitude/magnitude of whichever frequency bin was at index 40 of the input). Note that the second half of this array contains negative values, and only the magnitudes in the first half are used for analysis and calculations.
- The information from this array is what is used from the FFT results at the time of writing.

`vImag[]`:
- This array contains the imaginary/complex components of the FFT calculation results, which can be used in conjunction with the contents of `vReal[]` to calculate phase angle information (a.k.a the timing of particular frequency components).
- This information is not utilized outside of FFT library calculations at the time of writing.

The size of these arrays are determined by the window size, and are thus are given by the predefined `FFT_WIN_SIZE` value. This can be used for looping through the arrays.

Use of this library is actually fairly simple and only involves several function calls. To start, one must declare an `FFT` object. All code examples below are taken from the Vibrosonics project itself.

```
arduinoFFT FFT = arduinoFFT(vReal, vImag, FFT_WIN_SIZE, SAMPLE_FREQ);
```

Before the next function calls, make sure the sampled audio signal data is loaded into vReal[], and that vImag[] is zeroed for calculations.
```
// ~inside of a recursive loop, wherein 'i' is an iterator and spans the width of both arrays:
vReal[i] = (float)sample;
vImag[i] = 0;
```

Now for the function calls:

```
FFT.DCRemoval();
FFT.Windowing(FFT_WIN_TYP_HAMMING, FFT_FORWARD);
...
FFT.Compute(FFT_FORWARD);
FFT.ComplexToMagnitude();
```

- `DCRemoval()` removes the DC term from the rest of the signal. The DC term is a 0th frequency component of the input which contains the average of all the amplitude values in the sampling window, but this value can interfere with FFT calculations by diluting them.
- `Windowing()` applies a window function to the input, which is a mathematical function that alters sample data most prominently at the beginning and end of the window and tapers off towards the middle. This is to ensure a relatively smooth amplitude transition between sample windows, as harsh transitions can cause audio issues. `FFT_WIN_TYP_HAMMING` refers to the type of window function used, which is a [Hamming](https://en.wikipedia.org/wiki/Window_function#Hann_and_Hamming_windows) window in this case. Different window presets are available as part of the ArduinoFFT library and can be seen on their github page.
- `Compute()` does magical FFT calculations.
- `ComplexToMagnitude()` are more magical FFT calculations that leave `vReal[]` with the desired frequency band and magnitude pairs.

This is the extent of which ArduinoFFT is used in the program. The library does contain some other functions that could potentially be helpful for certain audio signal analysis situations, but documentation is sparse, so some digging through their github may be required to figure out how exactly they work and what they do.