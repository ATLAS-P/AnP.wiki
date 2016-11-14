For this exercise, write a program that implements a binary search algorithm to find a value in a list of integers.

Wondering what binary search is? Take a look at the following page: [https://www.khanacademy.org/computing/computer-science/algorithms/binary-search/a/binary-search](https://www.khanacademy.org/computing/computer-science/algorithms/binary-search/a/binary-search).

The program will first receive the integer that it needs to find in the array. Secondly, it will receive the number of values in the array. Then, it will receive all the values, which are sorted. For example:

```py
43    # The number to find
5     # The number of values in the array
19    # Now, 5 sorted values...
21
43    # There it is, index 2
53
92
```

The program will then need to output the index of the value it needs to search for. In the case for the previous input, fox example:

```py
2
```

In case the value is not present in the array, output `-1`.