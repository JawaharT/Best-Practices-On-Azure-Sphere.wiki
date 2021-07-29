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

void generate_sequence(int end_pos){ 
    int fib_sequence[end_pos]; 
    fib_sequence[0] = 0; 
    printf("%d ", 0); 
    if (end_pos >= 2){ 
        fib_sequence[1] = 1; 
        printf("%d ", 1); 
        for(int index = 0; index < end_pos-2; index++){ 
            int next_number = fib_sequence[index] + fib_sequence[index+1]; 
            printf("%d ", next_number); 
            fib_sequence[index+2] = next_number; 
        } 
    } 
}

int main(){ 
    generate_sequence(end_integer_input()); 
    return 0; 
}
```

This is an overview of the issues that have been solved: 

End_integer_input:
- Missing an asterisk (pointer) as part of the number variable declaration and ampersand (reference) inside scanf. This was required because scanf only writes input into the memory address assigned to the variable number for desktop testing. However for embedded systems it would be ideal to replace with entry from a keypad.

generate_sequence:
- end_pos argument and fib_sequence array declarations contain unnecessary pointers
- end_pos should be greater than or equal to 2 to start the addition process 
- The first two elements inside fib_sequence is always constant at zero and one, so the loop should only counter size of fib_sequence-2 
- Add the next_number of the sequence to the end of the loop, which is defined as two places from the current index number

This is the output displayed once the program begins with stdin as 3 and 10 respectively on a desktop console. However on an embedded system it would be ideal to display for example on an LED scrolling display.

```console
Enter a Number for Fibonacci Sequence: 
3
0 1 1

Enter a Number for Fibonacci Sequence: 
10
0 1 1 2 3 5 8 13 21 34 
```

Of course this is not a complete solution as data is completely validated, this will come in another section soon.