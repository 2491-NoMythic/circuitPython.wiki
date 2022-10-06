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

## Lots of repeated lines

If you were turning all the light on and off, you may have had code that looked very much like this:

```
from adafruit_circuitplayground import cp

while True:
    if cp.button_a:
        cp.pixels[0] = (100, 0, 0)
        cp.pixels[1] = (100, 0, 0)
        cp.pixels[2] = (100, 0, 0)
        cp.pixels[3] = (100, 0, 0)
        cp.pixels[4] = (100, 0, 0)
        cp.pixels[5] = (100, 0, 0)
        cp.pixels[6] = (100, 0, 0)
        cp.pixels[7] = (100, 0, 0)
        cp.pixels[8] = (100, 0, 0)
        cp.pixels[9] = (100, 0, 0)
    else:
        cp.pixels[0] = (0,0,0)
        cp.pixels[1] = (0,0,0)
        cp.pixels[2] = (0,0,0)
        cp.pixels[3] = (0,0,0)
        cp.pixels[4] = (0,0,0)
        cp.pixels[5] = (0,0,0)
        cp.pixels[6] = (0,0,0)
        cp.pixels[7] = (0,0,0)
        cp.pixels[8] = (0,0,0)
        cp.pixels[9] = (0,0,0)
```

Whew. That was a lot of typing. I hope you at least cut and pasted the lines. But you can always make mistakes that way, or maybe forget to increase the pixel id in between the `[ ]`

We want to reduce the amount of code we write. We are doing the same thing over and over with one very small change. Loops are a way we can accomplish this. But first, a quick into to variables. 

## Variables

If you have done any algebra, you know about variables. Look at this math equation and substitution of x:
```
x = 1
y = 2x + 3
y = 2(1) + 3
y = 5
```
We used variable x to solve for y. Programming variables work very similarly, but they can be boolean, strings, or numbers (or other things we will get to). Check out this version of turning on one neopixel. Note the very simple change.

```
from adafruit_circuitplayground import cp

while True:
    index = 0
    if cp.button_a:
        cp.pixels[index] = (100, 0, 0)
    else:
        cp.pixels[index] = (0,0,0)
```

We didn't say to turn on pixel 0, we said to turn on pixel `index`. We had set it to zero, so this does the same thing. Can you change this to set neopixel 4 on and off instead of 0?

If we wanted to update the index we could.

```
from adafruit_circuitplayground import cp

while True:
    index = 0
    if cp.button_a:
        cp.pixels[index] = (100, 0, 0)
        index = 1
        cp.pixels[index] = (100, 0, 0)
    else:
        cp.pixels[index] = (0,0,0)
        index = 1
        cp.pixels[index] = (0,0,0)
```

What did that do? Was that the same as our program that used 0 and 1? Lets change that just slightly to do a bit of math instead.

```
from adafruit_circuitplayground import cp

while True:
    index = 0
    if cp.button_a:
        cp.pixels[index] = (100, 0, 0)
        index = index + 1
        cp.pixels[index] = (100, 0, 0)
    else:
        cp.pixels[index] = (0,0,0)
        index = index + 1
        cp.pixels[index] = (0,0,0)
```

Did that do anything different? It shouldn't. It should work just the same, but we took the 0 and added 1 to it instead. So we still got pixels 0 and 1. Now, how would you get pixels 2 and 4 to light up instead?

Change the 0 to 2, and instead of + 1, do + 2:

```
from adafruit_circuitplayground import cp

while True:
    index = 2
    if cp.button_a:
        cp.pixels[index] = (100, 0, 0)
        index = index + 2
        cp.pixels[index] = (100, 0, 0)
    else:
        cp.pixels[index] = (0,0,0)
        index = index + 2
        cp.pixels[index] = (0,0,0)
```

Could you keep doing this to light up or turn off all the pixels? Sure, you could, but we have a better way. 

## Loop d loop

Now that we can see how variables work, and that they can change values, we talk about loops. We are going to talk about a `for` loop. Basically we are going to assign a variable several values from a range of values, and execute our formula, or code block for each variable.

`for x in range(0, 3):` would tell us that our variable `x` will start out as 0, and be 3 different values, so 0, 1, 2. It doesn't mean 0 to 3. If the statement was `for x in range(4, 3):` then `x` with start and 4, and be 3, 5, 6. Lets turn 5 pixels on and off with a for loop.

```
from adafruit_circuitplayground import cp

while True:
    if cp.button_a:
        for index in range(0, 5):
            cp.pixels[index] = (100, 0, 0)
    else:
        for index in range(0, 5):
            cp.pixels[index] = (0,0,0)
```

Woah, that was a lot less code.

Now try a couple more things like before, but use loops:

* change to set pixels 5 to 9 instead of 0 to 4.
* do left side with button_a, and right side with button_b

