# Pre-processing:

The videostream (individual frames) is first transformed from RGB to Grayscale.
A Gaussian blur is then applied to smooth out the scene.

Thresholding (adaptive) is then applied to transform the Grayscale image to a Monochrome output.
The Gaussian blur is used in the previous step to eliminate noise that could be thresholded to a wrong value (similar to a high-pass filter whereby sharp edges are smoothed out).