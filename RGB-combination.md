Invocation: `nightlight -out rgb.fits rgb red.fits green.fits blue.fits` with appropriate filenames for your channels and desired output.

The pipeline for RGB combination has four main phases: 1. preprocessing, 2. reference channel selection, 3. channel combination, 3. color postprocessing

# 1. Preprocessing

Generally the same as for [stacking](Stacking/). Useful steps include:

* Histogram peak scale and location detection. Good for color calibration of the black point
* Star detection. Good for color calibration of the white point
* Alignment. Good to make the color channels line up
* Background extraction. Useful if your subexposures have similar sky gradients. If they differ widely, run background extraction on each subframe

Not so useful steps, which are off by default, include:

* Dark and flat calibration. Typically done before stacking
* Cosmetic correction. Typically done before stacking

# 2. Reference channel selection

Same criteria as for [stacking](Stacking/): many stars, small star size as measured with half-flux radius (HFR).

# 3. Channel combination

* Each channel is normalized to [0,1]
* Channels are combined

# 4. Color postprocessing 

* Black and white point are adjusted iteratively based on sky background peak in histogram, and average color of detected stars
* Color saturation ...
* Selective color rotation. For Hubble palette
* Selective color saturation. To suppress yellow
* Auto curves
* Gamma
* Post-peak gamma
* Second black and white point adjustment
* Final black point clipping
* 
