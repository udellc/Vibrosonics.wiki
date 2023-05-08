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

Virtually all real sound is more complex than the simple sine wave displayed earlier. This is because they are the result of any number of simpler waves summed together, which can make viewing certain aspects of the audio signal (such as the amplitude of a particular frequency component) difficult.

<p float="center">
  <img src="https://user-images.githubusercontent.com/63334472/233787262-6ede85c8-d58e-402d-aa46-51703202872c.png" width="400" height="300"/>
  <img src="https://user-images.githubusercontent.com/63334472/233787308-d0cba67c-22f1-4e6a-b26d-09441d27cdd7.png" width="400" height="300"/> 
</p>

To work around this, a fast Fourier transform (commonly referred to as an FFT) is applied to the signal. Putting it shortly, this is a mathematical operation that converts the signal from its time domain to a frequency domain. The resulting data is, when graphed, a frequency to amplitude plot rather than the time to amplitude plots shown earlier. 

<p align="center">
  <img width="750" height="550" src="https://user-images.githubusercontent.com/63334472/233787859-a20cf03e-2ee1-4d84-9e91-575338c2012b.png">
</p>


Wikipedia once again provides a good illustration. As can be seen in the resulting bottom graph, it is now easy to determine which sound frequencies were present in the signal and at what volumes.

Because the ArduinoFFT library is used for this specific process in the program, it is not strictly necessary to have a full in-depth understanding of the math behind FFTs. However, it may be highly helpful to do some additional research on audio signal processing depending on what characteristics of sound one may wish to examine (such as a centroid's relation to the brightness of a sound).

# Digital Audio Processing Basics

- Sampling rate
- Window size
- Frequency Bins & Math