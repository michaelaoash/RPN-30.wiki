* Porting the project to SwiftUI, the new mode of UI design on apple apps. This would be a great exercise for them to learn what will eventually be the future of UI design on apple apps.
* The current code is rigid in terms of button placements. Constraints to place the buttons exactly where wanted makes it look good on the iPhone but currently unworkable on the iPad. SwiftUI can combine basic design with portability.
* The reason for this is that most apps will let Apple programmatically decide where the buttons should go based on the screen size and general UI principles. The original RPN-30 design overrides this to make it appear exactly how as wanted, pixel by pixel. Which ultimately is how professional print houses will design things (ultimate control). A SwiftUI exercise will be to (a) convert the UI to SwiftUI, (b) create a very good design with strong control over placement of the buttons and (c) make it work on the iPad (esp. in split screen mode! I just bought an iPad and split screen mode is amazing! Right now I do all my maths on it).
* Create a non-RPN mode for the calculator 🙂 Finding a way to create history in the calculator - so I easily go back and see how transactions took place. And then be able to rewind my work to an earlier state. This I think lends more to normal non-run calculators where you enter the full equation as one entry (which is actually a pretty cool benefit)
* Voice control through Siri 🙂 "RPN 30 sin 30 square plus cos 45 square"

And here is a thought that I had:
Here is a rough sketch of how Build-Your-Own-Keypad might work:
https://photos.app.goo.gl/ABwLv5a9dvN56vuB9.

Users would see the 9-digits of the keypad with their current long-tap functions (on the left) and they would see a library of available functions (on the right, maybe grouped by math category). User would tap and drag a function to a keypad button, replacing the current long-tap function with the new one.

There should probably be a draggable "no function" or "blank" option.

We might or might not want to protect people against assigning the same function to two keys. If a function that is already assigned to a key is dragged to a new key, then both keys should be updated (leaving the previous assignment blank and ready).

# More notes from Ashok

Basically there are two functionalities that can extend this calculator without compromising its simplicity.

* "Tabbed View": If you look at a lot of apps these days, e.g. WhatsApp, Instagram, even Apple's App Store app, look carefully at the bottom and how they are organised in "tabs" (typically four or five). This allows for a new UI page for each of the tabs. I will be implementing this, with the following five pages:

    - Charting - 2D and 3D charting across x,y and z axis

    - Advanced Input - When having to type very long equations to calculate, RPN is not ideal since you have to enter each of the numbers (maybe it is a little bit faster since you don't have to enter parentheses, but its very hard to check your prior input). Hence a page will be dedicated to entering 'freeform' long equations to calculate. Maybe even saving equations as custom functions so that you enter parameters and it computes.

    - Main page - the default calculator which will be used 90% of the time

    - Advanced Functions - Calculating Matrix Inverses, Monte Carlo Simulations, Basic Statistical Analysis, Regression Modelling, and other stuff that I will build over time

    - Settings & Held - Instead of having the settings like we currently have (which I didn't like), it will be its own page. I will also add a user guide here as it is a big gap in the current implementation. I also want to enable switching between RPN and normal entry to broaden the audience for the calculator
 
* "Popovers" (google modal view to learn more about it): If you use the default Apple mail app and try to create new message, notice how it creates a new screen that "pops over" the existing screen. This is modern way of UI implementation that reflects how we are increasingly multitasking and like to keep many windows open. The main benefit is that the eyes don't feel like we have moved to a new screen and its fluid within the current screen. I will add a popover function such that when you long press the 5 key, it will popover and give a selection of advance functions - pressing on any one of the functions will then input it into the calculator and dismiss the popover and return to the main calculator. I will do something similar for STORE/RECALL, so that instead of having to go STORE + 1, STORE + 3, RECALL + 1 etc, just press store and then a screen will pop up and you can select where to store it (and also see what is currently stored). For recall you can clearly see what value is stored where and then bring it in. This is slightly slower than the current implementation, but I think store and recall are "heavy" functions done at the end of a computation and the mind would expect spending a bit of extra time executing these. Did you know that they actually slow down calculators because humans feel more comfortable if the calculator took a little bit of time to calculate the result

* I will also convert this to SwiftUI and make sure it works in Portrait, Landscape and then on iPad. Subsequently over time I will extend the functionality of this software, sort of like a mini Matlab, but something based on how I traverse the field of mathematics.


![RPN-30 Development Ideas](https://drive.google.com/file/d/10azzF5plovYF81RDyvdENEq7X_YTdNZ7/view?usp=sharing)