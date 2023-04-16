# Current Issues
As of the latest release, the main known bugs and areas of improvement include the following:

## Wrong Detection

1. Due to the `cv::absdiff()` method of identifying the card rank, the following numbers tend to be mistakenly recognised as 10:
    * 6 -> 10
    * 8 -> 10
    * 9 -> 10
    * Q -> 10
    * 5 -> 3

This is due to numbers 6,8,9,Q being round and getting often recognised as a 0, used to identify the number 10. The number 5 is very similar to 3 hence why it is often wrongly detected.

2. Wrong detections due to varying ambient lighting conditions. The `cv::adaptiveThresold()` method seems to work out very well at the moment, however we find that further optimisation is possible. Good lighting conditions and a fairly dark board provide good contrast between the cards overall white colour against the board background colour, hence resulting in higher quality detections.

## Gameplay implementation
The gameplay implementation in the `GamePlay` class lacks the following features:

1. Accumulating multiple detections and filtering out erroneous (i.e. false) detections. Often times a card could first be detected as the wrong rank, thus resulting in the game mistakenly suggesting the wrong decision to the player. A "result accumulation" function could work out the most prevalent detection, e.g. out 10 total detections, before calling the `StrategyEngine` class to work out the optimum Blackjack strategy.

2. The `SPLIT` decision requires *two* hands for the player, hence additional logic to manage the gameplay. As of present this has not been implemented.