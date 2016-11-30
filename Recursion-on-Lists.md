Yay, it's recursion time! For this mini project, we would like you to write a program that calculates the depth of a nested list, along with the maximum number and the maximum number in the list.

As input, your program will receive a list in the format `[1, 5, [2, [3, 2], 8], 4]`.
**Tip.** Use `eval()` to interpret the input and use it in your code.

As output, your program should return three lines. On the first line, there's the *depth* of the list. This depth describes how deep the deepest list-in-a-list is. `[1, 2]` has depth `1`, `[1, [2, 3]]` has depth `2`, [[1], [2, [3]]]` has depth `3`, etc. The second line should show the *maximum* number in the list. The third line should show the *minimal* number in the list.

# Example
Input:
```py
[1, 5, [3, 2], [10, [2, [-3, 4]]]]
```

Output:
```
4
10
-3
```