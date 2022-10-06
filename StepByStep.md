Here we will start with a very basic program and have you build on it step by step. We will mostly use the neopixels here to teach basic programming in python.

## Simple program

If you were at one of our experience the team nights you might remember something similar to this:

```
from adafruit_circuitplayground import cp

while True:
    if cp.button_a:
        cp.pixels[0] = (100, 0, 0)
```

If you don't understand the import or while, head back to the [programming](Programming) page. Instead of just turning on the red led, we check `if` button_a is pressed, and then turn on a neopixel. `if` is how we make decisions in python. `if` condition equal truthy, then do something after the `:`. Our condition is whether the button_a is pressed. If pressed, it is True, and the block is executed.

Remember, the code block is what is indented, and we have another set of spaces, or another tab for the neopixel line. This time we can't set the neopixel to True to turn it on, we need to tell it the combination of red,green,blue to make the neopixel. We also have to tell it which pixel. See the `[0]`. In programming we often start with 0 instead of 1 to mean the first item. Just like in math we assign the right hand side to the lefthand side. So we are using the `cp` library to set `pixels[0]` to a color of (100, 0, 0) which is a red. Try it.

When you run this code, and press `button_a` the neopixel goes red. But it never turns off. Do you know why?

## Else

If you guessed that we never turned it off, you are correct. How would we turn it off if the button isn't pressed? We write an `else`. Basically it is an if the condition is not true, do this instead.

```
from adafruit_circuitplayground import cp

while True:
    if cp.button_a:
        cp.pixels[0] = (100, 0, 0)
    else:
        cp.pixels[0] = (0,0,0)
```

Notice that there is no "off". We just set the pixel to not show any red or green or blue. Now when you run this, the pixel only lights up while the button is pressed.

## Double your fun

How about getting two pixels to light up? How about pixels 0 and 1?

```
from adafruit_circuitplayground import cp

while True:
    if cp.button_a:
        cp.pixels[0] = (100, 0, 0)
        cp.pixels[1] = (0, 100, 0)
```

Now we have 2 pixels on. But we are back to not turning off again. Try putting in the `else` to turn off both pixels.

How about **all** the pixels. Can you write a program to get them all to turn on?

Did you remember to turn them all off? What about colors. Any different colors? Experiment.

There are two buttons. cp.button_a, and cp.button_b. Try these ideas next.

* Turn on left side lights with button a. Turn on right side with button b.
* Make all turn on red with button a. Make all turn on green with button b.

## Loop d loop


