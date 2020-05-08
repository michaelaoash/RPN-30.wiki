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