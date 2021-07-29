In this exercise we will validate the number entered in the Fibonacci program to be greater than or equal to one and an integer data type.

This exercise will demonstrate the ideal way to validate your inputs before use.  For instance, let's take the end_integer_input function from the Fibonacci program in a previous exercise and update it to validate user inputs to make sure they are appropriate for the generate_sequence function.

This is reminder of the end_integer_input function created as part of a previous section.

```c
#include <stdio.h> 

int end_integer_input(){ 
    static int number;

    // Use this for testing purposes
    // printf("Enter a Number for Fibonacci Sequence: "); 
    // scanf("%d", number);
    
    // For embedded systems, equivalent to keypad entry here
    number = 10;
    return (int)number; 
} 
```