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

Remember, the code block is what is indented, and we have another set of spaces, or another tab for the neopixel line. This time we can't set the neopixel to True to turn it on, we need to tell it the combination of red,green,blue to make the neopixel. We also have to tell it which pixel. See the [0]`. In programming we often start with 0 instead of 1 to mean the first item. Just like in math we assign the right hand side to the lefthand side. So we are using the `cp` library to set `pixels[0]` to a color of (100, 0, 0) which is a red. Try it.

When you run this code, and press `button_a` the neopixel goes red. But it never turns off. Do you know why?

## Else
