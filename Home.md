## How is this Tutorial intended to be used?

This tutorial is designed for beginners that are new to IoT and Embedded systems as well as C but have the basics of software development in high-level languages such as Python or JavaScript. Then this tutorial and the Azure Sphere platform are ideal for those getting started.

## What and Why are Best Practices Important?

This tutorial will guide you through the Azure Sphere platform as well as the basics of C development. This tutorial will run through examples of code showcasing how not to implement software and then explain the best practice to prevent it from happening. There will also be exercises to complement the learning spread across the Learn Module. 

## What is C?

C is a high level compiler based programming language that is used for desktop and embedded systems development. C unlike other high level languages provides the developer the ability to have finer control over memory and efficiency which is ideal for microcontrollers with very limited resources like Azure Sphere. One of the main reasons for this is because other higher-level programming languages such as Python are far too large for optimisation on low power and high performance. If you are coming from another programming language such as Python or JavaScript, it is also important to understand Assembly language. so here are the main differences between C and Assembly which are summarised below:

### Assembly:

|Advantages|Disadvantages|
|---|---|
|Hardware Oriented language|Lack of portability, Assembly can be different between microcontroller architectures|
|Not required to keep track of individual memory locations on the register|Difficult to debug|
|Fast in execution time|Complex and difficult to read syntax|

### C:

|Advantages|Disadvantages|
|---|---|
|Easier to understand than Assembly|Issue of scalability|
|It performs the same task all the time so there is no need for any hardware changes|Changing program may mean change of hardware|
|Low cost of development and build|Only supports the hardware it was designed for|

In addition to the tables above, C converts human readable programs into machine language (combination of zeros and ones) in an optimised manner due to it compiled nature. This increases performance in embedded systems. Other languages rely on large libraries which means they use more memory whereas C does not, so its more ideal for small embedded systems. C is, therefore, the perfect middle-ground between low and modern high-level languages. Hence this is the main language of choice for the Azure Sphere Circuit Boards.