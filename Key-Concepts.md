The page describes key concepts that will assist with understanding and developing the algorithms employed in the program.

# Basics Fundamentals of Sound 

Sound is manifested as a wave, which can be mathematically represented as an audio signal by using a sine or cosine wave. A basic example can be seen in the diagram below:

<p align="center">
  <img width="550" height="550" src="https://user-images.githubusercontent.com/63334472/233783869-3979e6c1-c612-404c-9edc-bcddd27bf486.png">
</p>

The characteristics of a wave have respective aspects of sound they correspond to. The amplitude of the wave, represented by the Y-axis, correlates with the volume of a sound. Note that the seemingly negative amplitude values below the X-axis don't mean that the volume is somehow less than quiet; they simply show which half of the period the wave state is currently in. Amplitude is a measure of the distance from the wave's equilibrium, so the further from 0 the wave is able to reach on the graph, the louder the sound.

The pitch of a sound is related to the wave's frequency, which is a measure of how much the wave can oscillate within a period of time. This is the inverse of the wave's period, which is how long it takes for a wave to complete a cycle of oscillation. A higher pitch corresponds to a higher frequency and therefore smaller period.

# Frequency Scaling of Pitch

An essential point to keep in mind when working with frequency is that the frequency value of a sound does not scale linearly with its perceived pitch. For instance, jumping between 200Hz and 400Hz will have a drastically more noticeable rise in pitch than going from 1600Hz to 1800Hz. This is because pitch actually scales logarithmically with frequency. The graphic below taken from Wikipedia nicely illustrates this point, wherein notes across several octaves are compared to their respective frequencies. As pitch increases, so too does the change in frequency between each note.

<p align="center">
  <img width="650" height="450" src="https://user-images.githubusercontent.com/63334472/233786348-00dd639d-4b2f-45a7-a13b-cfc712133389.png">
</p>
 
# Fast Fourier Transformations (FFTs)

Virtually all real sound is more complex than the simple sine wave displayed earlier. This is because they are the result of any number of simpler waves summed together, which can make viewing certain aspects of the audio signal (such as the amplitude/volume of a particular frequency/pitch component inside of the complex wave) difficult. 

<p align="center">
  <img src="https://user-images.githubusercontent.com/63334472/233787262-6ede85c8-d58e-402d-aa46-51703202872c.png" width="400" height="300"/>
  <img src="https://user-images.githubusercontent.com/63334472/233787308-d0cba67c-22f1-4e6a-b26d-09441d27cdd7.png" width="400" height="300"/> 
</p>

To work around this, a fast Fourier transform (commonly referred to as an FFT) is applied to the signal. Putting it shortly, this is a mathematical operation that converts the signal from its time domain to a frequency domain. The resulting data is, when graphed, a frequency to amplitude plot rather than the time to amplitude plots shown earlier.

<p align="center">
  <img width="750" height="550" src="https://user-images.githubusercontent.com/63334472/233787859-a20cf03e-2ee1-4d84-9e91-575338c2012b.png">
</p>


Wikipedia once again provides a good illustration. As can be seen in the resulting bottom graph, it is now easy to determine which sound frequencies were present in the signal and at what volumes. An FFT effectively splits a complex wave into some of its simpler wave components, which makes it easier to look at the amplitude of a particular frequency.

Because the ArduinoFFT library is used for this specific process in the program, it is not strictly necessary to have a full in-depth understanding of the math behind FFTs. However, it may be highly helpful to do some additional research on audio signal processing depending on what characteristics of sound one may wish to examine (such as a centroid's relation to the brightness of a sound).

As a side note, in this project, an audio signal is constructed and output as part of the program. This is done through constructing a number of waves, modifying them to fit a particular frequency and volume, and then adding them all together into a single carrier wave that contains the characteristics of its components. The act of adding these waves together to form a single one is a process referred to as additive synthesis.

# Digital Audio Processing Basics

The sections below describe several key numerical values that are very helpful to understand when it comes to processing digital audio.

## Sampling Rate

* Sampling rate is the measure of how many audio samples are being taken within the span of 1 second in order to form a digital signal. 
* Because higher frequencies have smaller periods, a higher audio sampling rate is needed to reconstruct them digitally.
* To build off of the last point, the [Nyquist-Shannon Theorem](https://en.wikipedia.org/wiki/Nyquist%E2%80%93Shannon_sampling_theorem) dictates that an audio signal can be perfectly reconstructed when the audio sampling rate is over double that of the highest frequency to be reconstructed. For instance, to ensure perfect capture of a signal with frequencies/pitch up to 20,000Hz, the sampling rate must be over that of 40,000Hz.
* For the purposes of this project, the sampling rate should be a power of 2 for calculation simplicity.

## Window Size

* Captured audio signal information is stored within a window (an array, in this application) of a predetermined length. For instance, a window size of 512 would mean there are 512 audio samples per window.
* Digital audio analysis (FFTs and the like) thus takes place on a window-to-window basis.
* The size of the window has tradeoffs. A larger window allows for greater frequency resolution, but poorer time resolution. Think of it as having more precise frequency measurements for less precise time measurements, or the other way around. [This resource](https://support.ircam.fr/docs/AudioSculpt/3.0/co/Window%20Size.html) explains the more in-depth math behind this well.
* After an FFT has been performed on an audio window, the first half the window contains frequency bins. The second half are negative values that are not used for analysis.
* The window size should be made a power of 2 in this application for calculation simplicity.


## Frequency Bins

* A frequency bin represents a set range of frequencies, the range of which is determined by the window size and sampling rate.
* Frequency bins are the result of FFT analysis on a window array, and comprise the first half of the array. Thus, the number of bins is equal to half of the window size.
* Post FFT operations, each window array index represents a single frequency bin which contains the average amplitude (volume) of sound for the range of frequencies represented by the bin.
* The range of a frequency bin in a given FFT result can be determined through dividing the highest frequency measurable by the sampling rate by half of the window size. Each bin represents a frequency step between 0 and the highest measured frequency, and the frequency range of the bin can be considered the size of the steps.


## An Example

Lets do a bit of basic math to demonstrate some of the concepts described above:


Given a sampling rate of 8192Hz, this will allow for accurate analysis of a digital signal with pitches up to 8192 / 2 = 4096Hz.

Lets compare two different window sizes: 256, and 512.

For time precision:

(Window Size / Sampling Rate) gives a measure of what length of time each data point in the FFT will represent.
```
512 / 8196 = ~0.062s
256 / 8196 = ~0.031s
```
As can be seen, a smaller window size gives more smaller and therefore more precise time slices for each window array index in FFT operations.

Conversely, for frequency precision:

(Max digital frequency / Number of bins) gives a measure of how large each frequency range is in each frequency bin in the post-FFT window array. 
Recall that the max digital frequency is half of the sampling rate, and the number of frequency bins is half of the window size.
```
(8196 / 2) / (512 / 2) = 4096 / 256 = 16Hz
4096 / 128 = 32Hz
```
Thus, with a window size of 512, the FFT results in 256 bins that represent a frequency range of 16Hz each, going all the way up to 4096Hz. With a window size of 256, the result is instead 128 bins with a range of 32Hz each. As can be seen, with a larger window size, there are more bins with a tighter frequency range per bin, allowing for a more specific pinpointing of amplitude data at a particular frequency. 

The particular values chosen in the actual program are explained in the program overview, but the general rationale behind why any particular value was chosen is essentially going to be because it provided the best compromise when testing between performance/responsiveness and how much processing power is required at those values.

# Things to Note in This Application of Digial Sound Processing
* The goal of this project is to create vibrations in the bass shaker, not to play sounds out of its speaker. This means the frequency range of the audio signal output is severely limited compared to that of audible sounds in general. This range is approximately from 10-200Hz from prior experimentation. Always check to make sure the bass shaker isn't playing audible noises.
* The job of the programmers is therefore to take information from the input audio signal, and pass enough of it along to this vibrational output to make it recognizably resemble the audio input. This can be difficult under the constraints of the narrow range of available frequencies in the output compared to the relatively massive audible frequency range humans can normally hear.
* A high level overview of the method used in the project to accomplish this is described in the section immediately below.

# Get That Bread(slicer)

A fundamental aspect of this project is how exactly an audio signal input gets turned into a vibrational output. To that end, the project utilizes a concept that has been repeatedly referred to as the "bread slicer" over its lifespan. No clue if that's an actual audio term, because Google didn't return much there, but that's what it's been called.

* Recall how any realistic, complex looking sound wave is the sum of any number of ordinarily shaped basic sine or cosine waves, and to create a complex sound signal, one can add together a number of simpler waves in a process referred to as additive synthesis.
* To create a complex vibrational output through the bass shaker that is reflective of the input audio, the process of additive synthesis can be used.
* Lets say the program has created 6 basic sine waves, like in the Mozzi implementation of the Vibrosonics program. This means 6 waves can be tuned in frequency and amplitude/volume to construct an output that recognizably resembles the input audio.
* Each of the 6 waves can now represent a component of the input audio. If those are added together, then the vibrational output ought to feel something like the audio input.
* The audio input has many, many components, however. How can they be represented in 6 waves? Representing all components is obviously infeasible.
* With the 6 waves, create 6 output "slices" at different steps of vibrational frequencies (e.g. wave 1/slice 1 could output at 12Hz, wave 2/slice 2 could represent 27Hz, etc.)
* Recall how, after FFT calculations, frequencies are represented in the first half of the window array as bins of a set range. Now, create 6 "slices" at different steps of audio frequencies. This is like creating 6 big frequency bins. Remember that, however, pitch scales logarithmically, so the slicers at higher steps of audio frequencies should contain more bins and therefore a greater frequency range. In the Vibrosonics programs, a curve equation is used to assign these slices rather than a linear one for that reason.
* This system of creating different slices of frequency bands is presumably why the system is called a "breadslicer."
* Now, average the amplitudes for every significant frequency component located within these 6 big frequency bins/slices.
* With these average amplitude values for each slice, multiply the amplitude of of each output wave slice by their relative step. Meaning, the lowest frequency slice of the input goes to the lowest frequency output wave, the second lowest frequency slice goes to the second lowest frequency output wave, and so on.
* All of the output waves/slices now contain the some of the relative frequency and amplitude characteristics of components of the audio input. Add them together into a single complex wave and output, and hopefully the vibrations are recognizable.

<p align="center">
  <img src="https://github.com/udellc/Vibrosonics/assets/63334472/c5ec4b1e-25b7-46ac-ac7b-51c65a3a61af">
</p>

The above image illustrates the raw concept of the breadslicer. Do remember that, as stated earlier, groups of frequency bins are generally associated with any given slice, not just one, as the amplitude value associated with any output slice is an average of a whole frequency range in an input slice. Additionally, the numbers used for the sake of example, so they are not necessarily completely accurate to what may be being used in the program.