## How is this Tutorial intended to be used?

This tutorial is designed for beginners that are new to IoT and Embedded systems as well as C but have the basics of software development in high-level languages such as Python or JavaScript. Then this tutorial and the Azure Sphere platform are ideal for those getting started.

## What and Why are Best Practices Important?

This tutorial will guide you through the Azure Sphere platform as well as the basics of C development. This tutorial will run through examples of code showcasing how not to implement software and then explain the best practice to prevent it from happening. There will also be exercises to complement the learning spread across all Learn Module. 

## What is Embedded C?

C is a language generally reserved for desktop applications however Embedded C has the added advantage of being able to manually control memory as well as be very similar to Assembly. This is ideal for microcontrollers with very limited resources because other higher-level programming languages such as Python are far too large for optimisation on low power and high performance.

The main differences between Embedded C and Assembly are summarised below in the two tables:

### Assembly:

|Advantages|Disadvantages|
|---|---|
|Hardware Oriented language|Lack of portability, Assembly can be different between microcontroller architectures|
|Not required to keep track of individual memory locations on the register|Long Programs require large memory|
|Fast in execution time|Complex and difficult to read syntax|

### Embedded C:

|Advantages|Disadvantages|
|---|---|
|Easier to understand than Assembly|Issue of scalability|
|It performs the same task all the time so there is no need for any hardware changes|Changing program may mean change of hardware|
|Low cost of development and build|Only supports the hardware it was designed for|

Embedded C is, therefore, the perfect middle-ground between low and modern high-level languages. Hence this is the main language of choice for the Azure Sphere Circuit Boards.