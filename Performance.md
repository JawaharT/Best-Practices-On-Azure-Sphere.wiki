## Introduction
In this section, you will learn the important aspects of keeping a high performance of your system as you want to balance it with longevity. This is achieved by using the limited resources as and when required and taking advantage of the architecture of the system. Moreover, with the Azure Sphere, the best and simplest way is to manage memory and use built-in modules. These best practices will guide you to manage an embedded system as most have to rely on none or passive cooling.

## Why Is Performance Important?
Performance is an important aspect of IoT devices and due to the limited resources available, it can be difficult to get the most out of them. One such example is to consider how power is managed throughout an embedded system designed to last longer than conventional devices (i.e., 10 years).

This can be achieved through multiple ways by the developer (not completed automatically by SphereOS): 

- Limit communication with the device in chunks (send all information to the cloud at once). This is especially useful for low power or long-range applications
- When not running and if running on batteries send the device to deep sleep which will save memory state into flash storage, to save power as well
- Switch off peripherals when not in use
- It is also useful to have multi-cell battery packs in series with low current (if possible), this will mean excessive power draw is prevented from a single battery cell and ensures power is drawn evenly across all cells leading to minimal power loss

## Deterministic behaviour

In IoT, deterministic behaviour can be linked to performance which varies between the kind of device created. Deterministic behaviour means the code needs to be executed within a given constraint and perform correctly as expected during a provided time window. For example, thermostats have to be deterministic to check the temperature of a given area within a specific time range and react accordingly (increase temperature if too cold).

### Examples of real-time and non-real-time systems

Real-time systems:

|Industry|Applications|
|---|---|
|Healthcare|Surgical Robots, Patient monitoring, Epidemic Trackers|
|Aviation|Satellite Tracking systems, Flight Simulators|
|Transportation|Autopilot system in self-driving cars, Navigation systems|
|Military|Radar systems, Antimissile systems|

Pandemic trackers for predicting the spread of a virus are real-time because they use current data (including time and stage of virus) for most likely scenarios. Furthermore, the consumer application for citizens uses contact tracing which must provide alerts to other contacts if tested positive. Satellite Tracking systems for Navigation are real-time because they need to pinpoint exactly where the source signal is to provide accurate timely guidance to the destination as well as track progress (in any industry from flights to cars). Antimissile systems need to determine and accurately predict the missile trajectory which can only be achieved through understanding the real-time sensor telemetry to prevent them from the target.

Non-Real-time systems:

Most systems under this category are not related to embedded systems such as software applications like Internet forums, email, and accounting programs.

There are hybrid systems that can be considered to be both real-time and non-real-time such as web applications for auctions. Auction web applications are real-time because objects can only be sold which can only be determined by bids during the session, however, they can also be non-real-time as an auction can be created anytime. 

## Handling Memory
Handling memory is also important for performance for small, embedded devices that have very little RAM onboard. It is important to have no memory leaks, these occur specifically when a program incorrectly manages memory allocations such as running code not being able to access objects in memory. This can lead to slow performance as there is a memory block that is being wasted. if not handled correctly, the program itself will crash.

The best ways of handling these memory leaks:
- Allocate all memory that is to be used upfront
- Free all manually allocated memory using the free function as mentioned in section 2 (heap management)
- Use a heap debugger to keep track of assigned memory (i.e. available on modern IDEs such as VS Code)

Memory leaks can be hard to find especially if there are dynamically assigned but if you are careful and consistent, they will be minimised. It is your responsibility as the developer to clean it up by freeing memory when completed with it because it is a small SOC.

## Use of built-in functions
There is no need to reinvent the wheel if not required, saves development time and can be safer to use than creating a unique version. This will increase performance because the codebase is reduced, which leads to the compiler running the program faster. Also, it is important to understand the minute differences between these built-in functions, for example, the strcpy and strncpy functions which have very similar purposes (i.e. are used to copy the contents of one string variable to another) but strncpy is clearly the better choice for embedded systems. The examples below will justify this choice.

Use of strcpy: 
```c

#include <stdio.h>
#include <string.h>

int main() {
    char original[] = "String";
    char copy[5];
    
    printf("%s\n", original);
    strcpy(copy, original);
    
    printf("%s\n", copy);
    return 0;
}

```

It is better to use the strncpy function because the strcpy is insecure as it will cause a buffer overrun as it will want to create a copy inside less space allocated to copy. But in this instance the behaviour is unspecified so there is a high chance that the program could crash in an embedded system where the memory is limited. But on the desktop it still works as shown below.

Output:
```console
String
String
```

Use of strncpy:
```c
#include <stdio.h>
#include <string.h>

int main() {
    char original[] = "String81314";
    char copy[7];
    
    printf("%s\n", original);
    strncpy(copy, original, 6);
    
    printf("%s\n", copy);
    return 0;
}
```

With the use of strncpy, we can see that the third argument limits exactly the amount to copy even if the original contains a longer string than anticipated. So it is the better string copy function to use in this particular application. It is important as an embedded systems developer to find and develop functions that always have the limited resources of the SOC in mind to avoid crashes that may not occur on the desktop.

Output:
```console
String81314
String
```

Strncpy has its third argument as six even though the string size allocation is seven because strings are considered as a one-dimensional array of characters which is expressed below:

```c

// ‘\0’ - denotes the end of the string, so a six character string requires size 7 array
char original[] = {'S', 't', 'r', 'i', 'n', 'g', '\0'};

```

## Summary
To summarise this section provides a glimpse into how you could manage the performance of your device without compromising on its longevity. This can be achieved by keeping in mind simple guidelines such as limiting communication to when it is required as well as the importance of understanding the built-in functions available and their capabilities. These can reduce heat generated by the SOC and lead to the longevity of a system.