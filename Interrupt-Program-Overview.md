This page is intended give a high level overview of the interrupt iteration of the Vibrosonics program.

# Digital Audio Processing Values

The sampling frequency, or `SAMPLING_FREQ` is set to 8192. The microcontroller appeared to struggle beyond 10000Hz, so this is brought to its highest value that is a power of 2 while remaining below 10000 for calculation efficiency and general extra processing headroom that comes with a lower sample rate.

The window size is 256. The larger window size is afforded in this version when compared to the Mozzi implementation due to more free processing power, and this grants more precise frequency bins with a range of 16Hz per bin.