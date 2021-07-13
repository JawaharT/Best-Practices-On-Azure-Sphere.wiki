Performance is an important aspect of IoT devices and due to the limited resources available, it can be difficult to get the most out of them. One such example is to consider how power is managed throughout an embedded system designed to last longer than conventional devices (i.e., 10 years).

This can be achieved through multiple ways: 

- Limit communication with the device in chunks (send all information to the cloud at once). This is especially useful for low power with long-range applications
- Send the device to deep sleep which will save memory state into flash storage
- Switch off peripherals when not in use
- It is also useful to have multi-cell battery packs in series with low current (if possible), this will mean excessive power draw is prevented from a single battery cell and ensures power is drawn evenly across all cells leading to minimal power loss

Handling memory is also important for performance for small, embedded devices that have very little RAM onboard. It is important to have no memory leaks, these occur specifically when a program incorrectly manages memory allocations such as running code not being able to access objects in memory. This can lead to slow performance as there is a memory block that is being wasted.

The best ways of handling these memory leaks:
- Free all manually allocated memory using the free method as mentioned in section 2 (heap management)
- Use a heap debugger to keep track of assigned memory (i.e. available on modern IDEs such as VS Code)
- Implement a garbage collector if the size of your project is large enough to justify one

Memory leaks can be hard to find especially if there are dynamically assigned but if you are careful and consistent, they will be minimised.



