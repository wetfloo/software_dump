Aperture Grille Latency Split Test

https://www.aperturegrille.com/software/



Gamers want the lowest latency possible, and the gaming hardware industry has happily reponded by providing low latency mice, keyboards, "1 ms" monitors, and much more... for a price. But how much does this actually matter? Can you even feel the difference between 5 or 10 or 20 milliseconds of lag? Aperture Grille's Latency Split Test (LST) is a program designed to help you determine your personal sensitivity to lag.

LST is a UE4 "game" which tasks you with choosing between two randomly presented scenes: one with no lag added, and one with a user-configurable amount of latency. Each test is composed of 16 trials. If you can correctly choose the high-latency scene at least 13 out of the 16 trials, you can be confident that you can feel a real, perceivable difference at that latency setting (more on this later). If you successfully complete a test, lower the added latency and try again. Once you can no longer score 13/16, that will be your sensitivity threshold.

Setup:
-Run in fullscreen or borderless mode. V-Sync is off by default.
-Cap frame rate to exactly 1000 FPS (1 ms frame time).
-If frame rate is under 1000 FPS, lower rendering resolution until 1000 FPS can be held continuously.

Test:
-Use mousewheel up/down to adjust the high testing latency.
-By default, low latency is set to zero, but this can be changed with CTRL + mousewheel if desired.
-Spacebar to begin test (or end test prematurely). Latency cannot be changed during a test.
-Right click when mouse is stationary to swap between A and B.
-Left click to select what you believe to be the high-latency scene.

Post-test:
-Decrease the latency until you can no longer correctly guess at least 13 out of 16 trials.



FAQ:

Why 13 out of 16 trials?

The p-value displayed during the test shows the probability of x or greater number of correct guesses in n trials if there were no difference between A and B. For example, if there really were no difference between A and B, there would only be a 1% chance (p=0.01064) of getting 13 or more out of 16 trials correct, thus you could reasonably conclude that a difference does exist between A and B. The lower the p-value, the more certain you can be that you are really discerning a difference between A and B rather than simply guessing. The p value is a cumulative binomial probability: P(X ≥ x).

Why 1000 FPS?

Latency Split Test can only delay your mouse input by an integer multiple of the current frame time. For instance, at 1000 FPS, each frame takes only 1 ms to render, so to add 30 ms of mouse lag, LST delays your mouse input by exactly 30 frames (1.0 ms * 30 = 30 ms). At frame rates lower (or higher!) than 1000 FPS, LST's "true" or "actual" lag will be non-integer. LST displays the "Actual" lag added next to the target lag.

Why do I need to stop moving the mouse before I change from A to B?

Swapping between real-time and delayed mouse input while in motion will necessarily cause an instantaneous change in speed during periods of acceleration or deceleration. This abrupt change can be used to "cheat" the test. For example, with a decelerating mouse, swapping from delayed to real-time input causes an abrupt, easily detectable stop. By requiring the mouse to be stationary before a scene change, LST can ensure that these crossover effects don't influence the outcome of the test.



Save Game Data:

Latency Split Test saves all user settings to the following directory:
\USER\AppData\Local\LatencySplitTest

To reset all settings or cleanly uninstall, delete that directory or run UninstallAppDataFiles.bat.



Controller key-binds (XBox):
-Menu Button:	Main menu
-View Button:	Start/Stop test
-Y:		Swap scene
-A:		Select correct choice
-L/R Analog:	Move vertical line



Special thanks to flood and pisto from the Blur Busters forum for inspiration, and Discorz for beta testing!
https://forums.blurbusters.com/viewtopic.php?f=10&t=1134#p8281
https://forums.blurbusters.com/viewtopic.php?f=10&t=1134#p8301



Version history:

0.4b
-Added low latency adjustment.
-Increased accuracy of "actual" latency computation.
-More accurate FPS/frametime counter (moving average instead of sample).

0.3b
-Added option to hide results during test.
-Added result UI after test completion.

0.2b
-Laggier scene is now re-randomized on start/stop test.
-Changed directions to specify a target 1000 FPS must be held.
-Added "Actual" lag next to target lag.
-Background swap between A and B helps decipher scene change.
-UE4 framerate counter now updates only 4 times per second for legibility.
-Initial controller support.

0.1b:
-Initial release