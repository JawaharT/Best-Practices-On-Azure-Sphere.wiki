# Solutions for Reliability

## Solution to exercise one

```c
#include <assert.h> 
#include <stdio.h> 

// Sequence generator 
int generate_sequence(end_pos){ 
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
    return fib_sequence[end_pos-1]; 
} 

// Testing without Framework 
int main() { 
  printf("Test Sequence with pos 2: "); 
  assert(1 == generate_sequence(2)); 

  printf("\nTest Sequence with pos 3: "); 
  assert(1 == generate_sequence(3)); 

  printf("\nTest Sequence with pos 4: "); 
  assert(2 == generate_sequence(4)); 

  printf("\nTest Sequence with pos 10: "); 
  assert(34 == generate_sequence(10));

  printf("\nTest Sequence with pos 47: "); 
  assert(1836311903 == generate_sequence(47));

  // Expected to fail, due to Int limits 
  printf("\nTest Sequence with pos 48: "); 
  assert(2971215073 == generate_sequence(48)); 
} 
```

Modifications made:

- Removed End_integer_input function, will now manually parse integers into generate_sequence 
- Generate_sequence will now return the last Fibonacci number; this is used to compare inside the assert test

The Assert function is designed to fail and end the current program at that point if the statement parsed is false. This is unlike modern testing frameworks that will test all assert statements and return the number of passed and failed tests.

```console
Test Sequence with pos 2: 0 1  
Test Sequence with pos 3: 0 1 1  
Test Sequence with pos 4: 0 1 1 2  
Test Sequence with pos 10: 0 1 1 2 3 5 8 13 21 34  
Test Sequence with pos 47: 0 1 1 2 3 5 8 13 21 34 55 89 144 233 377 610 987 1597 2584 4181 6765 10946 17711 28657 46368 75025 121393 196418 317811 514229 832040 1346269 2178309 3524578 5702887 9227465 14930352 24157817 39088169 63245986 102334155 165580141 267914296 433494437 701408733 1134903170 1836311903  

2Ubsu09tEj.o: /tmp/2Ubsu09tEj.c:42: main: Assertion `2971215073 == generate_sequence(48)' failed. 
Aborted 
```

As you can see above, these tests have shown the problems with the program which can be used to improve the reliability of the system it will be part of.

## Solution to exercise two

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main() {
    char ip4_address[20] = "124.12.45.123";
    char *remaining;
    int current_index_split = 0;
    
    remaining = strtok(ip4_address, ".");
    while (remaining != NULL) {
      int converted_remaining = atoi(remaining);
      if(!((converted_remaining >= 0) && (converted_remaining <= 255))){
          printf("A valid IPv4 address is not present.");
          return 0;
      }
      remaining = strtok(NULL, ".");
      current_index_split++;
    }
    
    if(current_index_split > 4){
        printf("A valid IPv4 address is not present.");
    }else{
        printf("A valid IPv4 address is present.");
    }
    return 0;
}
```

Output for "124.12.45.123":

```console
A valid IPv4 address is present.
```

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int main() {
    char ip4_address[20] = "124.123.452.123";
    char *remaining;
    int current_index_split = 0;
    
    remaining = strtok(ip4_address, ".");
    while (remaining != NULL) {
      int converted_remaining = atoi(remaining);
      if(!((converted_remaining >= 0) && (converted_remaining <= 255))){
          printf("A valid IPv4 address is not present.");
          return 0;
      }
      remaining = strtok(NULL, ".");
      current_index_split++;
    }
    
    if(current_index_split > 4){
        printf("A valid IPv4 address is not present.");
    }else{
        printf("A valid IPv4 address is present.");
    }
    return 0;
}
```

Output for "124.123.452.123":

```console
A valid IPv4 address is not present.
```

The ip4_address variable is used to show how you can verify an IP address coming in from a cloud stream inside your embedded system. As you can see through the use of strtok to split the address with a period as a delimiter. This allows checking each X<sub>number</sub> before moving on to the next X<sub>number</sub>. Once all are checked we can confirm if an IP address in the form of IPv4 is present.