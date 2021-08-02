Solution to exercise one:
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

Solution to exercise 2:

```c
int epollFd = -1;
static int buttonPollTimerFd = -1;
static int buttonAGpioFd = -1;
static int buttonBGpioFd = -1;

// Will return 0 on success or -1 on failure
static int InitPeripheralsAndHandlers(void){

    // Task 1: Create Instance of CreateEpollFd
    epollFd = CreateEpollFd();
    if (epollFd < 0) {
        return -1;
    }

    // Task 2: Open button A GPIO as input
    Log_Debug("Opening Button A as input.\n");
    buttonAGpioFd = GPIO_OpenAsInput(AVNET_MT3620_SK_USER_BUTTON_A);
    if (buttonAGpioFd < 0) {
	Log_Debug("ERROR: Could not open button A GPIO.\n");
        return -1;
    }

    // Task 3: Set up a timer to poll the buttons (in seconds)
    Log_Debug("Poll opened for buttons. Press A for Sensor Readings.\n");

    struct timespec buttonPressCheckPeriod = {0, 1};
    buttonPollTimerFd = CreateTimerFdAndAddToEpoll(epollFd, &buttonPressCheckPeriod, &buttonEventData, EPOLLIN);
    
    if (buttonPollTimerFd < 0) {
        return -1;
    }

    return 0;
}
```

This is an overview of the issues that have been solved:

- Task one and two involves creating an instance of Epoll and the output is checked if the poll creating us successful before use

- Task two involves opening input to button A from the board similarly to task one check if the connection was successful before use

- Task three involves creation of the timer to poll for button A. The buttonPressCheckPeriod defines how long the interval is in the poll instance. The buttonPollTimerFd is an instance of the timer created using buttonPressCheckPeriod and the ButtonTimerEventHandler which will be created in a later exercise. The timer instance is then similarly checked if it was created successfully before use.