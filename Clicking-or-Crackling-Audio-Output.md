This page is intended to address potential solutions to the potential issue of crackling audio output, which was one of the most common problems that cropped up during development.

# Why does it happen?

In the vast majority of cases, clicking/crackling noises on the software end are caused by large transient amplitude changes in the output. In other words, it is a very sudden spike in amplitude (either upwards or downwards) wherein the next amplitude value of the output wave is of a significantly different magnitude to the prior one.

# What can cause this?

Two of the biggest causes noted during development were output buffer underflow and a lack of smoothing.

## Buffer Underflow

As described in other pages, Mozzi rapidly fills a circular output buffer array that outputs its values on a timer-based interrupt. A potential problem that can occur here is with heavier code. If code in either `updateControl()` or `updateAudio()` is too costly to run in time, the ring buffer will not be able to completely fill with new wave data before the interrupt sends the array contents to be output. This creates many opportunities for sudden amplitude spikes and therefore clicking/crackling in the output.

## Lack of Smoothing

This program revolves heavily around modifying the amplitude values in the output waves such that it is reflective of the input. Depending on the math used, it is very possible (even likely) that there will be cases where the resulting amplitude value is different enough in magnitude from the prior value that it can create a clicking noise. To solve this issue, a smoothing algorithm is used to ensure relative continuity amongst amplitude values.

# What Can be Done?

If this issue occurs, there are several things that can be tried to improve results.

* **Make the code as efficient as possible.** This may be easier said than done, but despite the ESP32 being relatively powerful microcontroller, the program is up against the wall in processing power. Having to read in and analyze audio as much as possible in real time on top of having to run the already inherently costly Mozzi sound synthesis can make for a delicate balancing act. Code efficiency is actually a common enough issue with the Mozzi library that they have a [help page](https://sensorium.github.io/Mozzi/learn/hints/) with some tips on writing efficient code on their library site.
* **Try lowering Mozzi's** `CONTROL_RATE`**.** `CONTROL_RATE` determines how often all the analysis code in `updateControl()` is run, so this can lighten processor load and potentially solve buffer underflow issues. However, keep in mind that because `updateControl()` contains the analysis functions and the mapping of their results to the output, lowering `CONTROL_RATE` will make the software less responsive to incoming audio. Lowering `CONTROL_RATE` by a significant amount can be helpful for debugging, but in the final product, it is desireable to use the highest `CONTROL_RATE` the processor can handle. Remember that this value should be a power of 2 to avoid further risk of audio glitches.

* **Experiment with smoothing functions and/or double check the math.** If clicking is occurring when buffer underflow shouldn't be issue (e.g. at a very low `CONTROL_RATE`), it is likely that something in the math is causing inordinately spikey amplitude changes. If the math is functional but spikes still occur, try using a smoothing algorithm to taper any problematic amplitude changes so that they are more in line with the prior value.

* **Make sure you aren't printing to the console or serial plotter.** While these tools are very useful for checking if particular values are proper, it has been observed that this is processor intensive enough to cause clicking while in operation.
