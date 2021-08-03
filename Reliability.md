## Introduction

This section comprises of building on top of the previous section, as well as making sure your C code is reliable enough to be used in the long term. This is because unlike traditional devices most IoT systems such as your smart home thermometer are destined to run uninterrupted for at least ten years. Therefore building reliable C programs is important to keep these systems in check.

## Best Practices for Reliable C Development

To reliably take advantage of Azure Sphere and write C that can last a long time which is important for IoT and Edge devices. Here are some C related best practices for your next project:
- Create an Enum for exitcodes for debugging purposes as well as any potential errors that may occur in the future once deployed. This can also be used as a plan to make sure any possible error that could occur be handled appropriately.

- Have specific methods for I/O events from all peripherals.

- It is ideal to use as many static and constants as possible and avoid dynamic variables.

- Embedded systems will have a reusable philosophy, and in the case of Azure Sphere, it is ideal to design C programs with methods that can be reused for simplicity, debugging, maintenance, and increase prospects of upgrades.

- Perform software and hardware tests such as static code analysis and multimeter tests respectively.

These can help keep hardware run longer also assist in keeping components last.

To keep an embedded system reliable for as long as possible it is important as a developer to find and create appropriate timeslots for updates to:
- Latest version of SphereOS, to keep it as secure as possible

- Enable 'cloud-test' command which will also disable the C GDB debugger to put the board onto its deployment state

- Obtain run-time telemetry to remotely diagnose any devices

- Also its ideal to update devices in the field to fix existing or to provide new functionality

## What are Watchdog Timers?

These are simple countdown timers after a specific time interval has elapsed inside the SOC, if the board has gone beyond its intended usage. For example, if the program has executed incorrectly, corrupted data or memory. Watchdog Timers can also be useful to detect software anomalies and automatically reset the board if any are detected, especially if the hardware is used in harsh environments. 

## Testing

Testing is an important aspect of software and hardware development, this is because it provides analytics on whether or not to trust the device when deployed. Testing from a software standpoint is important to consider the Test-Driven Development (TDD) approach. This approach suggests writing tests before the algorithm itself because it provides the baseline for finding any possible errors or missing requirements which will ensure that that it works as intended once solved. 

However Azure Sphere development does not work in a similar way to desktop applications, sometimes it may or may not be possible to write programs that can have unit tests written around functions without significantly changing the software itself (hard in a C environment to perform).

### For Embedded Systems
Create long-term test environments for specific staged releases. Also create an environment with no debug facilities with telemetry. But if it is possible to write your code that can be tested with unit tests then it is recommended.

However hardware testing is more appropriate, where the code is uploaded to an embedded system (PCB), external mechanisms can be developed to test the original system that has been designed. These hardware tests can range from simple multimeter tests to make sure components like Inductors, Capacitors, and resistors work to Monitor Input Lag tools for measuring input latency on computer screens.

## Summary

From this unit, you have learned the best ways to keep your devices running as long as possible with the most minimal amount of degradation to the hardware possible, including the importance of testing. It is best to keep these tips in mind as you continue this module and on your projects.