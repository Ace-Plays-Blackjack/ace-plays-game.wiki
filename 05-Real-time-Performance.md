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
By explicitly including the pass by reference `&` symbol, we tell the compiler were to look and save some time.