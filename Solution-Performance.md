Solution to exercise one:

```c
#include <stdio.h> 
#include <string.h> 

int get_number_of_strings(){ 
    int number; 
    
    // Use this for testing purposes
    // printf("How many Strings (>1 only)? "); 
    // scanf("%d", &number);
 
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

  // Bubble Sort 
  for(input_number=1; input_number<=entries; input_number++){ 
    for(input_position=0; input_position<=entries-input_number; input_position++){ 

       if(strcmp(main_array[input_position], main_array[input_position+1])>0){ 
    	   	strcpy(temp, main_array[input_position]); 
    	   	strcpy(main_array[input_position], main_array[input_position+1]); 
    	   	strcpy(main_array[input_position+1], temp); 
      } 
    } 
  } 

   printf("\nSorted Strings:"); 
   for(input_number=0; input_number<=entries; input_number++){ 
       printf("%s", main_array[input_number]); 
   }
   return 0; 
}
```

This is an overview of the bubble sort algorithm: 
- The outer loop will traverse through all entries inside the main array via the index called input_position variable 
- The inner loop focuses on the number of remaining comparisons to make before any comparation 
- Inside the inner loop, the if statement each entry is compared with the next entry using the strcmp function which returns 0 if equal and >= 1 if not equal 
- If the outcome of the statement is true, then these three things occur: 
- Move current item in main_array[input_position] to temp 
- Reverse positions of items in main_array[input_position], main_array[input_position+1] 
- Entire temp array into main_array[input_position+1] position

Next the items inside the main_array are printed in order from smallest to largest. An example of this program run is below, sorting characters/words in alphabetical order.

```console
How many Strings (>1 only)? 
4
Please enter all 4 strings separated by an enter space. 
f
y
w
j

Sorted Strings:
f
j
w
y

How many Strings (>1 only)? 
3
Please enter all 3 strings separated by an enter space. 
hello
apple
eight

Sorted Strings:
apple
eight
hello

How many Strings (>1 only)? 
dfsa
Number of entries has to be Greater than or Equal to 1.
```

Solution to exercise two:
```c
#include <stdio.h>
#include <ctype.h>
#include <string.h>

int main(){
    // Equivalent input from an embedded system, max 8 chars
    char user_password[8] = "chj2";
    
    int current_password_index  = 0;
    while(current_password_index  < strlen(user_password)){
        char current_char = user_password[current_password_index ];
        if(!isalnum(current_char)){
            printf("This password is not alphanumeric.");
            return 0;
        }
        current_password_index++;
    }
    printf("This password is alphanumeric.");
    return 0;
}
```

Output for input (chj2):
```console
This password is alphanumeric.
```

```c
#include <stdio.h>
#include <ctype.h>
#include <string.h>

int main(){
    // Equivalent input from an embedded system, max 8 chars
    char user_password[8] = "ch%j2";
    
    int current_password_index  = 0;
    while(current_password_index  < strlen(user_password)){
        char current_char = user_password[current_password_index ];
        if(!isalnum(current_char)){
            printf("This password is not alphanumeric.");
            return 0;
        }
        current_password_index++;
    }
    printf("This password is alphanumeric.");
    return 0;
}
```

Output for input (ch%j2):
```console
This password is not alphanumeric.
```

In short a character is alphanumeric if it is either a letter between A-Z (lower case included) or a positive real integer. This program takes the input string at with eight maximum characters and uses a loop to check if each individual character within the string is alphanumeric. As long as each character within the string is alphanumeric, the final output to the console is "This password is alphanumeric." otherwise "This password is not alphanumeric." is displayed.