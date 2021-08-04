## Introduction

This section is devised to show how you can better optimise your code for the efficiency and robustness of hardware in mind. This will also enable you to take better advantage of C.

## Pointers and References

Important to understand this concept as it forms the basics of C language.
A pointer stores the memory address of the variable whereas a reference refers to an alias for a variable which C does not support. De-referencing refers to the access of the value for a memory address that the pointer stores using the * operator.

Example 1: Represent an array as a pointer

Non-ideal Way:

```c
#include <stdio.h>

int main(){
    // Not meant to work
    const int size = 5;
    int general_array[4]; // Valid indexes are 0,1,2 and 3 only

    for (int temp = 0; temp < size; temp++){
        // Access violation occurs when out of bounds occurs when temp = 4
        general_array[temp] = temp;
        printf("%d ", general_array[temp]); 
    }
    return 0;
}
```

Ideal Way is to Fix general_array initialisation without using a pointer:

```c
#include <stdio.h>

int main(){
    const int size = 5; 
    int general_array[size]; 
 
    for (int temp = 0; temp < size; temp++){ 
        general_array[temp] = temp;
        printf("%d " , general_array[temp]);
    }
    return 0;
}
```

This will prevent the access violation presented as the array should not be initialised as a pointer and general_array should be the same size as the loop bounds. This example will prevent the ArrayOutOfBounds exception caused by a buffer overflow because the general_array’s size is depicted by a constant.

Beginners are weary of common run-time errors such as segmentation violations like ‘segmentation fault’, these occur when the program attempts to access memory that is not allowed to use. These are very difficult to determine the cause as programs will completely crash. The best function to handle this error is to use debuggers such as GNU’s GDB to backtrack into the core file that is dumped by your program to find the problematic memory reference and fix it from there.

## Heap Management

The heap is an important part of an embedded system’s RAM as it is a priority for statically stored resources. For small embedded systems the allocation and garbage collection are completed manually because of the small SOCs present on the PCBs. There can be problems if underestimated or overestimated for example it can cause runtime exceptions and wasteful use of resources respectively.

The heap is managed manually through the function malloc for memory management. On the other hand, if variables or data structures are initialised automatically without malloc, it means they are saved inside the stack (i.e., Size variable inside the previous example).

Example 2: De-referencing value of a pointer after it has been freed from heap

Non-ideal way:

```c
#include <stdio.h>
#include <stdlib.h>

void main(void){
    // Not meant to work
    int *number = (int*)malloc(sizeof(int));

    *number = 99;
    free(number);
    *number = 100; // Will cause undefined behaviour
}
```

Ideal Way:

```c
#include <stdio.h>
#include <stdlib.h>

void main(void){
    int *number = (int*)malloc(sizeof(int));
    *number = 99;
    
    // Free allocated memory like this
    if (number != NULL){
        free(number);
        number = NULL;
    }
}
```

In general, it is always best to allocate memory manually upfront. As well as a free variable that should never be used again, and as good practice should be set to NULL, if it is ever used again an access violation exception crash will occur and can be easily fixed during development. Both program look and run very similarly but the unideal way reflects how it is easy to manage memory poorly.

The built-in malloc function is used to allocate variable space inside the heap. Before freeing the space, it is best to check if the variable is not NULL because the heap can get fragmented and not contiguous if not appropriately completed. In addition, it also acts as a check if the heap becomes corrupted (i.e., the number is NULL). 

Azure Sphere has a built-in memory management unit inside the ARM processors which is required to avoid the register overwriting assembly with variables. This will also cause problems if you need to run this program on other SOCs if memory is handled incorrectly.


## Speed optimisation better than size optimisation

It is important to optimise your code because it will improve code quality and efficiency. But balancing it without compromise to code readability and performance (more on this in a later section). The best way to start optimising involves writing a solution that works first then it can be written smaller with more memory efficient algorithm (optimisation). This involves performing more operations with the minimum amount of memory usage required. The compiler in Azure Sphere contains optimisations flags. Once turned on they make the compiler attempt to improve performance at compile time expense as well as try to debug the program. The optimisation is completed by the compiler's knowledge of the program. 

In most cases, it is important to minimise work inside loops by using as many constants as possible. The best function to optimise for speed is to factorise the loop counter and store it as a temporary constant. This can dramatically speed up calculations inside loops as well as making sure RAM usage is minimal. But since the example provided is small, the compiler will probably optimise the code anyway. 

Example 3: Minimise loop calculations

Non-ideal way:

```c
#include <stdio.h>

void main(void){
    const int size = 250;
    int arr[size];
    
    // Only used once so not very elegant
    int a = 1; b = 2; c = 99;

    for(int counter = 0; counter < size; ++counter){
        arr[counter] = ((c % b) + a) * counter;
        printf("%d\n", arr[counter]);
    }
}
```

Ideal Way:

```c
#include <stdio.h>

void main(void){
    int size = 100;
    int arr[size];

    for(int counter = 0; counter < size; ++counter){
        arr[counter] = ((99 % 2) + 1) * counter;
        printf("%d\n", arr[counter]);
    }
}
```

If the constants remain in global or local scope, it can optimise the runtime of the system in an efficient manner.

## Handling hardware interrupts and polling

Interrupts is a hardware mechanism to communicate to the CPU that attention for an external I/O peripheral is required through an interrupt signal. Whereas polling is a software protocol designed to only check if a peripheral has communicated to the CPU during its allocated time period (timer).

Desktop Application Interrupts are tasks handled by low level parts of the operating system. They then are queued before called by the OS before analysed by the application. Interrupts wait for any hardware response unlike polling. However Azure Sphere does not have access to Interrupts due to security access problems that it will cause. So development of high level applications in Azure Sphere will have to be completed via software polling even though it is not the most efficient function.

Example 4: Example Timer for polling buttons on Azure Sphere AVNET MT3620 Board

```c
// Will not work, on its own

// Poll time set in milliseconds
struct timespec buttonPressCheckPeriod = {0, 1000000};

// Creating the poll
buttonPollTimer = CreateTimerFdAndAddToEpoll(epollFd, &buttonPressCheckPeriod, &buttonEventData, EPOLLIN);

// Exitcode to terminate program if there is a problem with poll timer
if (buttonPollTimer == NULL) {
    return ExitCode_Init_ButtonPollTimer;
}
```

This example is not intended to run directly. Epoll has no limitation on the number of peripherals that can be monitored and provides context on possible I/O events.

## Summary

Here you have seen how to take advantage of pointers, manage the heap inside your SOC, handle speed versus size, and poll buttons through real examples which show how to handle small systems efficiently.

In the exercises coming up, printf is used to quickly display the outputs to the console, but can be translated to embedded systems depending on the hardware used. The logic in the programs and the idea behind the best practices is more important to understand as part of these exercises.