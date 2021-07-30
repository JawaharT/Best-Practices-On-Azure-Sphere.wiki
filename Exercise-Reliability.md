In exercise one, we will write Test Cases using Assert for the Fibonacci program developed in a previous section. It is important to be able to write simple unit test cases that test the behaviour of programs (if it is possible, as mentioned previously), this will provide a glimpse into how well these algorithms can be trusted to be reliable for the long term. Make simple changes to the Fibonacci program to easily be able to write simple test cases.

For a quick reminder here is the Fibonacci program written earlier.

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

As part of exercise two, develop an IP Address validator program. Using the following conditions for IPv4 and IPv6 respectively:
IPv4:
- Form of X<sub>1</sub>.X<sub>2</sub>.X<sub>3</sub>.X<sub>4</sub> 
- Where each X<sub>number</sub> is between 0 and 255

IPv6:
- Form of X<sub>1</sub>.X<sub>2</sub>.X<sub>3</sub>.X<sub>4</sub>.X<sub>5</sub>.X<sub>6</sub>
- Where each X<sub>number</sub> is a valid four digit hexadecimal number

For a version of the correct solutions to both exercises and explanations [click here](Solution-Reliability).