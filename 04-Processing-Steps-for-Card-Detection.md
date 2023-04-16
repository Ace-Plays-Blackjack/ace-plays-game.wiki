# The DetectCard Class
All processing is performed within this class. The processing pipeline is described here.

## Pre-processing

The videostream (individual frames) is first transformed from RGB to Grayscale.
A Gaussian blur is then applied to smooth out the scene.

Thresholding (adaptive) is then applied to transform the Grayscale image to a Monochrome output.
The Gaussian blur is used in the previous step to eliminate noise that could be thresholded to a wrong value (similar to a high-pass filter whereby sharp edges are smoothed out).

## Edge Detection

The `cv::findContours` method works on binary images. This tool can be used in shape analysis and object detection.
By finding the contours in the binary image, rectangular shapes can be extracted (i.e. _card-shaped_ shapes) and the card detection process can start.

Shapes that qualify as cards are stored in a `Card_params` type structure, where the cards' XY coordinates and contours are kept for later processing.

## Card Processing and Identifying the Cards' Ranks
The `preprocess_cards()` method obtains all the qualifying cards' coordinates, isolates the corner where the Rank (and Suit) are located and performs a flattening operation to account for potential camera distortion for cards appearing at the edge of the frame.

The identification of the card Rank is done by using a pre-stored image that acts as a template, whereby the isolated Rank will get compared against. The template that provides the minimum `cv::absdiff()` of the isolated Rank with the template is considered the most _probable_ detection.