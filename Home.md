[Start]
 |
 v
[Input List of Natural Numbers]
 |
 v
[Initialize n = Length of List]
 |
 v
[Initialize swapped = False]
 |
 v
[Loop: i = 0 to n-1]
 |
 v
[swapped = False]
 |
 v
[Loop: j = 0 to n-i-1]
 |   |
 |   v
 | [Compare arr[j] > arr[j+1]]
 |   |
 |   v
 | [Yes]
 |   |
 |   v
 | [Swap arr[j] and arr[j+1]]
 |   |
 |   v
 | [Set swapped = True]
 |   |
 |   v
 | [No]
 |   |
 |   v
[End Loop]
 |
 v
[Check if swapped is still False]
 |   |
 |   v
 | [Yes - Array is Sorted]
 |   |
 |   v
 | [Break Loop]
 |
 v
[End Loop]
 |
 v
[Display Sorted List]
 |
 v
[End]
