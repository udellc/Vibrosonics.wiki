This page lists several potential avenues of improvement for the Vibrosonics program.

# General Code Optimization, But...

Given that a higher `CONTROL_RATE` directly makes the software more responsive to input, finding ways to optimize the code by restructuring logic or using simpler but still effective math could directly improve the usability and quality of the product. However, what seems to be by far the best way to improve performance is listed in the next suggestion.

# Recommend Code Optimization: Retiring the Use of Mozzi

Currently, in the repository, there exists an interrupt-driven implementation that is intended to give the same functionality without the use of the Mozzi library. Whilst Mozzi is a powerful and relatively versatile library for sound output, it also was not designed for this specific application and comes with its own set of working constraints on top of inherently consuming a considerable amount of processor overhead. Its adoption was largely centered around making sure synthesizing waves and outputting an audio signal was doable without potentially eating lots of development time and risking falling behind. Constructing a native way of doing sound output would very likely lead to significantly better performance and less convoluted code. As of the time of writing, a considerable amount of progress has already been made in the "interrupt" implementation, but outputting an audio signal through the onboard DAC remains incomplete.

# Supporting Stereo I/O

The current iteration of the program only supports mono input and output, and will only produce sound on the left side of a stereo output. Adding support for Stereo would make this considerably more versatile as a product. There are some remnants of experimenting with this in the code, which is why some variable names include a left and right version.

# General Fine-tuning of Output

In addition to just general experimentation with existing breadslicer parameters to see how output is affected, there are some potential approaches to improve the functionality of the product. One may be to include different preset settings for different types of music or even just environmental sound wherein the breadslicer slices are placed at frequencies to be more reflective of the different frequencies involved in that type of audio input.

Genuine, consistent, and good feature recognition in analysis is another potential route, but in the experience of this development year, some of these features (especially singing) may be too much of an ask on a microcontroller in addition to being conceptually complex in general. Perhaps some microcontroller AI implentation could work, but that's almost another field entirely. Something consistent in pitch such as components of a drum set would be much more feasible, however.