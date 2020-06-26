Welcome to the nightlight wiki!

# Processing Pipeline

## Stacking

Stacking operates on a set of input files to produce a monochrome output stack for a single color channel. If there is enough main memory, it uses one large batch. Otherwise, the list of input files is split into random batches of the largest size that will fit into memory. Use `-stMemory 8000` to e.g. assign 8000 MiB of memory for stacking. 

The pipeline for stacking has four main phases: preprocessing, reference frame selection, postprocessing and stacking. 

### Preprocessing

Preprocessing operates on a batch of files in parallel. It encompasses:

  - Load file. Currently limited to FITS image format
  - Subtract master dark if given via `-dark filename.fits`
  - Divide by master flat if given via `-flat filename.fits`
  - Extract a single color channel, if this is a color filter array (CFA) File from a one-shot color (OSC) camera. Via ``-cfa RGGB -debayer R`, using the color filter array value for your camera and the desired channel to extract
  - Cosmetic correction of bad pixels which are more than N standard deviations, also called sigmas, away from the local median. Via `-bpSigLow 3.0 -bpSigHigh 5.0`. Pick the values which work for your camera.
  - Optional NxN binning, via `-binning 2` for 2x2 and so on.
  - Histogram peak location and scale detection (for normalization later). Location and scale estimation methods can be selected via `-lsEst N`, where 0=mean/stddev, 1=median/MAD, 2=IKSS, 3=iterative sigma-clipped sampled median and sampled Qn (standard)
  - Star detection and half-flux radius calculation (for image alignment later). You can parametrize the threshold pixel value for detecting stars via `-starSig 10.0`, providing the desired number of sigmas. Bad pixels can be filtered out here via `-starBpSig 5.0` vs. the local median, this is fast even if you choose not to run global cosmetic correction. Finally, you can set the radius of stars to consider with `-starRadius 16` giving the desired radius in pixels. 
  - Background extraction. Set the desired grid spacing in pixels via `-backGrid 128`. Detected stars are automatically masked out. You can save the generated masks for inspection by providing a filename pattern like `-back back%04d.fits`.  
  - You can optionally store the results of Preprocessing by providing a filename pattern like `-pre pre%04d.fits`, which will save to pre0000.fits, pre0001.fits and so on. 

### Reference frame selection

This is a global step. Nightlight picks the frame with the highest quotient of number of stars divided by  average half-full radius (HFR).

### Post-processing

Post-processing again works on batches of files in parallel. 

  - Histogram normalization to the reference frame. You can select which kind of normalization happens with `-normHist 3`, where 0=do not normalize, 1=location and scale, 2=black point shift for RGB align, 3=auto
  - Image alignment to the reference frame, also called registration. Result is two linear equations transforming image to reference frame coordinates. Enable with `-align 1`, disable with `-align 0`. You can choose how many of the brightest stars to use for initial alignment, say 20 via `-alignK 20`. You can also set an error threshold above which alignments (and frames) are discarded, via `-alignT 1.0`. 
  - Image projection to the reference frame. This uses the equation from alignment to project all pixels with bilinear interpolation
  - Results can again be stored to disk with a filename patter like `-post post%04d.fits`

### Stacking

  - Choice of algorithm
  - Choice of weights. 
  - Results are written to out.fits, or whatever is given via `-out result.fits`
  - The stacks for each batch are incrementally combined with weighted mean stacking, using the number of frames in each batch as the weight.

## RGB combination

To be described

## LRGB combination

To be described
