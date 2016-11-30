Who doesn't like a nice-looking frame around their words. For this assignment, we'd like you to take a list of words, and put a frame around it to make it look all nice!

As input, your program will receive a list on words, all on separate lines. Then, it should output a frame that looks like the following one (for the inputs `cow`, `programming`, `yo`, and `amazing`):

```
***************
*     cow     *
* programming *
*     yo      *
*   amazing   *
***************
```

The words should be in the same order, and all be centered horizontally in a frame of asterixes. The longest word should have one space on each side (see `programming` above), and the spaces around the other words should adapt in order to make the frame rectangular. In case the number of spaces on one line is odd, put the most spaces on the right side (see `yo` above).