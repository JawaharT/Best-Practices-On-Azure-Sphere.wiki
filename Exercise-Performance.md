In exercise one, we will create a program that will sort user inputs in alphabetical order using Bubble Sort. In exercise two, we will create a program that will check if a sequence is alphanumeric. To find out what an alphanumeric character is [click here](https://en.wikipedia.org/wiki/Alphanumeric).

Here is start to the first program for you to complete, remember to make sure it is as performant as it can be. This only includes the retrieving of user inputs part of the exercise.

```c
#include <stdio.h> 
#include <string.h>

int get_number_of_strings(){ 
    int number;

    // Use this for testing purposes
    // printf("Enter a Number for Fibonacci Sequence: "); 
    // scanf("%d", number);
    
    // For embedded systems, equivalent to keypad entry here
    number = 3;
    if (number >= 1){ 
        return number; 
    }else{ 
        return 0; 
    }
} 

int main(){ 
  char main_array[10][20], temp[10];
  int entries, input_number, input_position; 
  entries = get_number_of_strings();

  if(entries == 0){ 
      printf("Number of entries has to be Greater than or Equal to 1."); 
      return 0; 
  }

  printf("Please enter all %d strings separated by an enter space. ", entries);

  // Input all strings to sort using fgets 
  for(input_number=0; input_number<=entries; input_number++){ 
      fgets(main_array[input_number], sizeof(main_array), stdin); 
  } 

   // Create Bubble or any Sorting algorithm here 

   // Print the sorted strings here

   return 0;
} 
```


For a version of the correct solutions and explanations to both exercises [click here](Solution-Performance).