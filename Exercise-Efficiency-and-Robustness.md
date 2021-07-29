In this exercise we will develop a simple Fibonacci program which asks for a number (index) from the user and shows the Fibonacci sequence up until that index (i.e., 4 as an input would yield: 0 1 1 2).

To understand and to learn more about the basics of Fibonacci, have a look at this webpage: [click here](https://en.wikipedia.org/wiki/Fibonacci)

The below code is a start into the development of this exercise but there are issues with this program that range from the use of pointers as well as logical errors that need to be fixed to produce the correct result.

```c
#include <stdio.h>

int end_integer_input(){ 
    static int number;

    // Use this for testing purposes on the desktop
    // printf("Enter a Number for Fibonacci Sequence: "); 
    // scanf("%d", number);
    
    // For embedded systems, place keypad entry here
    number = 10;
    return number;
} 

void generate_sequence(*end_pos){ 
    int *fib_sequence[end_pos]; 
    fib_sequence[0] = 0; 
    printf("%d ", 0); 
    if (end_pos >= 1){ 
        fib_sequence[1] = 1; 
        printf("%d ", 1); 
        for(int index = 0; index < end_pos; index++){ 
            int next_number = fib_sequence[index] + fib_sequence[index+1]; 
            printf("%d ", next_number); 
            fib_sequence[index] = next_number; 
        }
    }
}

int main(){
    generate_sequence(end_integer_input()); 
    return 0;
}
```

The main issue with this program is the Int Data Type size limitation which means after the 47th index of the sequence the numbers are too large to be held inside four bytes (Int data type definition) which leads to what is called an overflow. To prevent this from happening, the use of the Long data type is better as it can hold number larger than 32767. 

For a version of the correct solution and an explanation for the differences [click here](Solution-Efficiency-and-Robustness). 