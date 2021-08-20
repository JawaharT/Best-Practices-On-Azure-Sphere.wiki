## Introduction

This section is devised to show how you can better optimise your code for the efficiency and robustness of hardware in mind. This will also enable you to take better advantage of C.

## Pointers and References

Important to understand this concept as it forms the basics of C language. A pointer is an object that stores a memory address. References on the other hand refer to existing variables by another name, sharing the same memory address as the existing variable but also using its own stack space but this is not possible in C. De-referencing refers to the access of the value for a memory address that the pointer stores using the * operator. The main purpose behind using a pointer is to save memory space and in return execute programs faster, this is important to keep in mind especially for embedded systems. 

Example 1: Common Mistakes and how to use Pointers in arrays

These are the common mistakes beginners make when attempting to understand pointers and values:

```c
// For demonstration purposes only 

#include <stdio.h> 

void main() { 
    int a, *ab;

    // ab is an address but a is not 
    ab = a; // Error 

    // &a is an address but *ab is not 
    ab = &a; // Error
} 
```

The correct version:

```c
// For demonstration purposes only 

#include <stdio.h> 

void main() { 
    int a, *ab; 

    // Both &a and ab are addresses 
    ab = &a; 

    // Both a and *ab values  
    *ab = a; 

    int b = 3; 
    int *ba = &b; 

    // Print 3 to console because: int *ba = &b; is equivalent to int* ba; ba = &b 
    // Essentially creates &b and assigns it to pointer ba 
    printf("%d", ba);   
} 
```

A beginner may write a program that loops through an array without the use of a pointer such as an example below:

```c
#include <stdio.h> 

void main(){ 
    int general_array[5] = {0,1,2,3,4}; 
    size_t size = sizeof(general_array)/sizeof(general_array[0]); 

    for(int element = 1; element < size; element++){ 
        printf("%d", general_array[element]); 
    } 
} 
```

But for large-sized arrays, this can become problematic inside embedded systems that do not have the memory size available. In addition, we can use pointers to access array elements because array variables during compilation are converted to pointers in most cases. There are two main cases whereby this may not occur: 

- Array is used as an argument to the sizeof operator 

- Array is used as an argument to the address of operator (&) 

But it is important to remember that pointers and arrays are not the same.

The ideal way to access the contents of an array using a pointer:

```c
#include <stdio.h> 

void main() { 

// Initalise an array 
  int general_array[5] = {0, 1, 2, 3, 4}; 

  // general_pointer is assigned the address of the second element 
  int* general_pointer = &general_array[1];  

  printf("*general_pointer = %d \n", *general_pointer);   // Prints 1 
  printf("*(general_pointer-1) = %d \n", *(general_pointer-1));  // Prints 0 
  printf("*(general_pointer+1) = %d", *(general_pointer+1)); // Prints 2 
}
```

Beginners are weary of common run-time errors such as segmentation violations like ‘segmentation fault’, these occur when the program attempts to access memory that is not allowed to use. If this occurs during the development of your program, you can use debuggers inside Visual Studio or Visual Studio Code to backtrack and find the memory issue. This is because they can cause complete crashes if not fixed appropriately.


## Heap Management

The heap is a specific part of the memory like the stack but used for dynamic storage that is managed by malloc and free functions in C. On the other hand, if variables or data structures are initialised automatically without malloc, it means they are saved inside the stack.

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

int main(void) {
    int* number = (int*)malloc(sizeof(int)); // Can be performed for other data types too 

    // Check if malloc has succeeded 
    if (number != NULL) {
        // Succeeded, assign value and continue program as normal 
        *number = 99;
    }else {
        // Failed, exit program and log the issue
        return 0;
    }

    // Free allocated memory
    if (number != NULL) {
        free(number);
        number = NULL;
    }
    return 0;
}
```

In general, it is always common to allocate memory (malloc) manually upfront. As well as a free the number variable before the system shut down or if it should never be used again, and as good practice should be set to NULL if it is ever used again an access violation exception crash will occur and can be easily fixed during development. Both programs look and run very similarly but the unideal way reflects how easy it is to manage memory poorly. 

The built-in malloc function is used to allocate variable space inside the heap, if the number returns a NULL pointer and sets errno to EN0MEM and crashes if malloc fails, if successful on the other hand, the value is assigned and the program can continue as normal. The freeing of allocated memory inside the heap is performed similarly to checking if the initialisation was successful through the use of an if statement. In addition, it also acts as a check if the heap becomes corrupted.

### Overview of Visual Studio Memory Management Diagnostic Tool

This is a quick demonstration of the example above that can be run on an Azure Sphere. First open the AzureSphereHeapManagementExample inside Visual Studio, any Azure Sphere board can be used for this example. Insert a breakpoint at line 5 that contains the malloc number declaration. Enter F5 or Click on 'Debug' menu and 'Start Debugging' to run the code inside Azure Sphere. It will take a few seconds to build and deploy the application. If you are unable to deploy, please use the commands below inside a Windows Powershell with a connected Azure Sphere board to remove existing applications present on the board before continuing:

```PowerShell
azsphere device sideload delete
azsphere device restart
```

Once begun you should see the Diagnostics Tool sidebar appear, outlining the current memory usage of the Azure Sphere board, Device Output and Autos consoles are also shown below:

![Start of Example](media/HeapMemoryUsageExampleForSection2.png)

Once you click F10 or 'Step Over' is clicked, you can see the pointer number will hold the value 99 (seen inside the Autos console), this means the malloc has been successful, shown below:

![Memory Allocated](media/SuccessfulMemoryAllocation.png)

Once you 'Step Over' again, the memory can be seen to be successfully freed with an arbitrary value, shown below:

![Memory Freed](media/FreedMemory.png)

This example is designed to show that Visual Studio IDE provides the diagnostics tool to help debug any memory issues as well as highlight the importance of memory as it becomes very difficult to manage memory for embedded applications.

## Speed optimisation better than size optimisation

It is important to optimise your code because it will improve code quality and efficiency. But balancing it without compromise to code readability and performance (more on this in a later section). The best way to start optimising involves writing a solution that works first then it can be re-written smaller with a more memory-efficient algorithm (optimisation). This involves performing more operations with the minimum amount of memory usage required. The compiler in Azure Sphere contains optimisations flags. Once turned on they make the compiler attempt to improve performance at the compile-time expense. The optimisation is completed by the compiler's knowledge of the program. 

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
    const int size = 100;
    int arr[size];

    for(int counter = 0; counter < size; ++counter){
        arr[counter] = ((99 % 2) + 1) * counter;
        printf("%d\n", arr[counter]);
    }
}
```

## Handling hardware interrupts and polling

Interrupts is a hardware mechanism to communicate to the CPU that attention for an external I/O peripheral is required through an interrupt signal. Polling is a software operation where the SoC of an embedded system waits until an external device has responded for a specific duration of time (initialised by a timer).

Desktop Application Interrupts are tasks handled by low-level parts of the operating system. They then are queued before being called by the OS before analysed by the application. Interrupts wait for any hardware response, unlike polling. However, the development of Azure Sphere applications does not have access to hardware-based interrupts, so all external devices are handled by polling.

Example 4: Example Timer for polling buttons on Azure Sphere AVNET MT3620 Board

```c
// Demonstration purposes only

// Poll time set in milliseconds
struct timespec buttonPressCheckPeriod = {0, 1000000};

// Creating the poll
buttonPollTimer = CreateTimerFdAndAddToEpoll(epollFd, &buttonPressCheckPeriod, &buttonEventData, EPOLLIN);

// Exitcode to terminate program if there is a problem with poll timer
if (buttonPollTimer == NULL) {
    return ExitCode_Init_ButtonPollTimer;
}
```

This example is not intended to run directly.

## Summary

Here you have seen how to take advantage of pointers, manage the heap inside your SOC, handle speed versus size, and poll buttons through real examples which show how to handle small systems efficiently.

In the exercises coming up, printf is used to quickly display the outputs to the console but can be translated to embedded systems depending on the hardware used. The logic in the programs and the idea behind the best practices are more important to understand as part of these exercises.