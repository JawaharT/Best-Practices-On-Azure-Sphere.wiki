## What is an Azure Sphere?

![Azure Sphere Platform Components](media/azure-sphere-components.png)

Azure Sphere is a high-level embedded system platform developed by Microsoft for IoT development. The platform is built on a security-first approach, the Azure Sphere components are listed here:

- Microcontroller unit (MCU)
- Security Service for Authentication, Update, and Failure Reporting
- Operating System


# MCU Architecture

![MCU Architecture](media/azure-sphere-mt3620-soc.png)

- Pluton for the security subsystem
- Application Processor: ARM Cortex-A for low power use, such as running the OS
- 16MB of Flash Memory
- Greater than 4MB of SRAM
- Wi-Fi connectivity for cloud support
- ARM Cortex-M for real-time processing
- I/O firewalls separating each component
- Multiplexed I/O for hardware connected via Grove or Click Connectors


# Operating System

![OS Layers](media/azure-sphere-os-layers.png)

Microsoft manages security updates, so developers only must focus on building the system.


# What are the different boards available on the Azure Sphere Platform?

There are multiple different PCB boards available to get started such as Version 1 and 2 of the AVNET MT3620 SOC as well as the two types of development boards.

## MT3620 Starter Kit Board
![MT3620 Starter Kit](media/azure-sphere-starter-kit.png)

## Dev Board
![Dev Board](media/azure-sphere-big-dev-board.png)

## Mini Dev Board
![Mini Dev Board](media/azure-sphere-mini-dev-board.png)


# How to set up an Azure Sphere?

The setup steps are available here: [Azure Sphere claim of device](https://docs.microsoft.com/en-us/azure-sphere/install/claim-device?tabs=cliv2beta)