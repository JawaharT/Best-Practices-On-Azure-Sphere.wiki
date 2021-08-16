# Summary

The final exercise is to deploy the final level application in your Azure Sphere to your own IoT Central application. Majority of the project code has already been completed in previous exercises.

1. Start Visual Studio Code.
2. Click Open folder.
3. Open the Best Practices App folder.
4. Open the Learn Module Lab folder.
5. Click Select Folder or the OK button to open the project.

Configure your own IoT Central app using the following Learning Pathway from unit one to eleven to run this project in its entirety: [IoT Central Application](https://docs.microsoft.com/en-us/learn/modules/develop-secure-iot-solutions-azure-sphere-iot-central/1-introduction)

In this module, you have got started with the basics of Azure Sphere. You have also run an application on Azure Sphere to retrieve sensor information on a button press using the Starter Kit Boards.

We have also seen the basics of C and how it compares to other languages and why it is the chosen language of Azure Sphere. We have also developed a key understanding of the importance of best practices from Efficiency to Security as well as their application. For example, understanding pointers as part of Efficiency to data validation in Security.

Also had an in-depth look at the Azure Sphere MCU, operating system, and the safety architecture and how to take advantage of them to build high-level embedded systems using the best practices. We have also used the best practices to complete simple exercises to demonstrate these guidelines in real use.

## Summary of the Best Practices

As part of the Performance section we have learned the importance of using the right type of built-in functions. In this final exercise, you can see multiple instances of log_debug used to print to console than the use of printf. This is because during runtime it is ideal to keep track and record what is happening internally as the application is run, whereas printf is not designed for such use. As seen below inside main.c:


As part of the Security section we have learned that it is important to validate the application certificates. In this final exercise, you can see we connect to Azure IoT Central which specifically uses a X.509 certificate for a secure connection through the internet instead of using connection string. This is because the connection created will be mutual as both the IoT Central App and the Azure Sphere device are identifying each other. This is demonstrated below:


As part of reliability section we have learned it is ideal to have minimal dynamically declared variables as well as specific I/O handlers. In this exercise at the top of main.c, there are static variables initially declared for handling buttons and polls. This is because they will be used throughout the application lifetime and its important to keep them as up to date as possible. Main.c also includes a specific I/O handler for A and B buttons on the AVNET MT3620 Board (i.e. ButtonTimerEventHandler). These examples are demonstrated below:


As part of the Efficiency and Robustness section we have learned that it is vital to to know how to keep track of memory and use of polls in an embedded device. In this final exercise, in main.c contains an example of each:

- Track memory statistics if the app is run under the debugger using VS Code ``` DEBUG_LIB "libmalloc" ``` library added to azsphere_target_add_image_package and ``` "HeapMemStats": true ``` added to capabilities inside CMakeLists.txt
- The polls used are for the buttons using epoll and a timer is added which stops the app if no button is pressed within a one second time limit which is seen inside the ButtonTimerEventHandler function.

Through this Learn Module you have learned a small number of best practices to be able to develop your own embedded system.