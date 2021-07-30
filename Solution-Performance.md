Solution to exercise:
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

In short, a character is alphanumeric if it is either a letter between A-Z (lower case included) or a positive real integer. This program takes the input string with eight maximum characters and uses a loop to check if each individual character within the string is alphanumeric. As long as each character within the string is alphanumeric, the final output to the console is "This password is alphanumeric." otherwise "This password is not alphanumeric." is displayed.