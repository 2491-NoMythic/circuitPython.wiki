Here we will start with a very basic program and have you build on it step by step. We will mostly use the neopixels here to teach basic programming in python.

## Simple program

If you were at one of our experience the team nights you might remember something similar to this:

```
from adafruit_circuitplayground import cp

while True:
    if cp.button_a:
        cp.pixels[0] = (100, 0, 0)
```

Instead of just turning on the red led, we check **if** button_a is pressed.
