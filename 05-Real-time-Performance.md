Fast responses and good real-time performance have been achieved by implementing the following technics

# Multi-threading
The program spawns 2 threads:
* The `std::thread camThread`
* The `std::thread procThread`

## The Camera Frame Capture thread
The **Camera** thread is responsible for capturing threads. This thread runs a `while loop` that continuously captures frames.
When a new frame is captured, it is passed on via a `CallbackLinker` `nextCallback()` method to the **Processing** thread.

## The Processing thread
The **Processing** thread performs all card detection processing. This thread also runs a `while loop` that only performs processing when a new frame has arrived from the **Camera** thread. This allows for smart management of resources, as both threads run in parallel and the processing-heavy operations are only executed upon a new frame arrival via the **Camera** triggered callback.

# Passing data by reference (&)
`cv::Mat` objects hold RGB values of the captured camera frames. By passing such large data structures by reference we manage to increase speed and real-time responsiveness as we avoid copying data while working down the pipeline.

Similarly, pass by reference is used everywhere in our program, whenever large data structures need to be passed from one method to another.
This is because the C++ compiler calls the default class copy constructor when passing the class `by value` as a method argument. 
By explicitly including the pass by reference `&` symbol, we tell the compiler where to look and save some time.

# Avoid re-calling methods or already performed calculations
* Frequently the `.size()` method is used to create a `for-loop` iterable that depends on the size of an array. If the `.size()` method is called more than once during a processing step, it is first called and stored as an `int` variable to only be calculated once.
The same approach has been used for many other cases.

* OpenCV methods hide a lot of complexity under the hood. We make sure to only perform them once per processing cycle to reduce processing complexity.
For example, the `cv::approxPolyDP()` method is called in the `DetectCard::find_cards()` method. The identified corner points of each card for **the entire frame** are stored in the `Card_params` structure to be re-used, instead of re-doing all the same processing a second time within `DetectCard::preprocess_cards()`.