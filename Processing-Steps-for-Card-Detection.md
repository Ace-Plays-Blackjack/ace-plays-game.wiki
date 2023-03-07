# Pre-processing

The videostream (individual frames) is first transformed from RGB to Grayscale.
A Gaussian blur is then applied to smooth out the scene.

Thresholding (adaptive) is then applied to transform the Grayscale image to a Monochrome output.
The Gaussian blur is used in the previous step to eliminate noise that could be thresholded to a wrong value (similar to a high-pass filter whereby sharp edges are smoothed out).

# Edge Detection

The cv::findContours method works on binary images. This tool can be used in shape analysis and object detection.
By finding the contours in the binary image, rectangular shapes can be extracted (i.e. _card-shaped_ shapes) and the card detection process can start.