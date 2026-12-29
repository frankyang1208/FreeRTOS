# FreeRTOS and Microchip PIC32 Embedded Applications

## Overview

This repository contains the FreeRTOS distribution, including the FreeRTOS kernel, supplementary libraries, example projects, and application development for the Microchip PIC32 microcontroller platform.

The PIC32 application development focuses on integrating embedded firmware with a real-time operating system. The project demonstrates the use of FreeRTOS as a foundation for developing multitasking embedded applications on a resource-constrained microcontroller.

The original FreeRTOS kernel, libraries, examples, and upstream project documentation are provided by the FreeRTOS project. The PIC32 application code represents application-level development in this repository, separate from the upstream FreeRTOS components.

## PIC32 Application Development

### Target Platform

| Component | Technology |
| --- | --- |
| Microcontroller family | Microchip PIC32 |
| Operating system | FreeRTOS |
| Firmware development | Embedded C |
| Application model | RTOS-based embedded applications |
| Application integration | MCU peripherals, interrupt handling, task-level processing, and hardware/software integration |

### Application Architecture

```text
+-----------------------------------------------------+
|                PIC32 Application Firmware           |
|         Application Tasks / Device Processing       |
+-----------------------------------------------------+
|                  FreeRTOS Kernel                    |
|   Scheduling | Task Management | Synchronization    |
|   Queues | Timers | Memory Management               |
+-----------------------------------------------------+
|       PIC32 Peripheral Drivers and MCU Support      |
+-----------------------------------------------------+
|              Microchip PIC32 Microcontroller        |
+-----------------------------------------------------+
```

### Embedded RTOS Development Scope

The PIC32 application section covers the following areas of FreeRTOS-based firmware development:

- Application task creation, scheduling, and priority management.
- Inter-task communication and synchronization using FreeRTOS primitives.
- Integration of interrupt-driven processing with application tasks.
- Embedded C application and peripheral driver integration.
- Configuration of the FreeRTOS kernel for the target microcontroller.
- Resource-aware firmware design, debugging, and hardware/software integration.

These are the principal RTOS application development areas. The exact functionality, peripheral configuration, FreeRTOS version, and build instructions depend on the selected PIC32 application project.

The supplementary FreeRTOS libraries and upstream demos are included as reference and reusable components; their presence does not imply that every library is enabled in the PIC32 application.

## Upstream FreeRTOS Release Information

The following release information is retained from the original FreeRTOS README for reference. Consult the repository's submodule revisions and project configuration to determine the actual component versions used by the PIC32 application.

### FreeRTOS 202411.00

The [FreeRTOS 202411.00](https://github.com/FreeRTOS/FreeRTOS/tree/202411.00) release updates FreeRTOS Kernel, FreeRTOS+TCP, coreMQTT, corePKCS11, coreHTTP, coreJSON, AWS IoT Over-the-air-Updates (OTA), AWS IoT Device Shadow, AWS IoT Jobs, AWS IoT Device Defender, Backoff Algorithm, AWS IoT Fleet Provisioning, coreSNTP, SigV4, and FreeRTOS Cellular Interface libraries to their [202406-LTS](https://github.com/FreeRTOS/FreeRTOS-LTS/blob/202406-LTS/CHANGELOG.md) versions. It also updates coreMQTT Agent to v1.3.0 and MbedTLS to v3.5.1. This release also adds ARMv7-R No_GIC Port Demo, ARMv7-R MPU Port Demos and FreeRTOS_Plus_TCP_IPv6_Demo Windows Simulator Demo. Additionally, all WinSim Demos are updated to use TLSv1.3. This release also updates WolfSSL to version v5.6.4.

### FreeRTOS 202212.00

The [FreeRTOS 202212.00](https://github.com/FreeRTOS/FreeRTOS/tree/202212.00) release updates FreeRTOS Kernel, FreeRTOS+TCP, coreMQTT, corePKCS11, coreHTTP, coreJSON, AWS IoT Over-the-air-Updates (OTA), AWS IoT Device Shadow, AWS IoT Jobs, AWS IoT Device Defender, Backoff Algorithm, AWS IoT Fleet Provisioning, coreSNTP, SigV4, and FreeRTOS Cellular Interface libraries to their [LTS 2.0](https://github.com/FreeRTOS/FreeRTOS-LTS/blob/202210-LTS/CHANGELOG.md) versions. It also updates coreMQTT Agent to v1.2.0 to be compatible with coreMQTT v2.X.X, and updates MbedTLS to v3.2.1. This release also adds Visual Studio static library projects for the FreeRTOS Kernel, FreeRTOS+TCP, Logging, MbedTLS, coreHTTP, and corePKCS11. With the addition of the static library projects, all Visual Studio projects have been updated to use them. Additionally, all demos dependent on coreMQTT have been updated to work with coreMQTT v2.X.X.

## Getting Started

The [FreeRTOS.org](https://www.freertos.org) website contains a [FreeRTOS Kernel Quick Start Guide](https://www.freertos.org/Documentation/01-FreeRTOS-quick-start/01-Beginners-guide/02-Quick-start-guide), a [list of supported devices and compilers](https://www.freertos.org/RTOS_ports.html), the [API reference](https://www.freertos.org/Documentation/02-Kernel/04-API-references/01-Task-creation/00-TaskHandle), and many other resources.

### Building the PIC32 Application

1. Clone this repository and initialize any Git submodules.
2. Open the selected PIC32 application in its supported Microchip development environment.
3. Select the PIC32 microcontroller and toolchain required by the application.
4. Review the application configuration, including `FreeRTOSConfig.h`, device settings, and peripheral interfaces.
5. Build, program, and debug the application on the corresponding target hardware.

Use the specific PIC32 application project configuration to determine the supported compiler, device part number, and programming method.

### Getting Help

You can use your GitHub login to get support from both the FreeRTOS community and directly from the primary FreeRTOS developers on the [active support forum](https://forums.freertos.org). The [FAQ](https://www.freertos.org/Why-FreeRTOS/FAQs) provides another support resource.

## Cloning This Repository

This repository uses [Git submodules](https://git-scm.com/book/en/v2/Git-Tools-Submodules) to bring in dependent components.

**Note:** If you download the ZIP file provided by the GitHub UI, you will not get the contents of the submodules. The ZIP file is also not a valid Git repository.

To clone this PIC32 application repository, copy its HTTPS or SSH URL from the **Code** menu on GitHub and use:

```bash
git clone --recurse-submodules <repository-url>
```

Replace `<repository-url>` with the actual URL of this project.

### Windows and Symbolic Links

If using Windows, because this repository and its submodules contain symbolic links, set `core.symlinks` to true with the following command:

```bash
git config --global core.symlinks true
```

In addition to this, either enable [Developer Mode](https://docs.microsoft.com/en-us/windows/apps/get-started/enable-your-device-for-development) or use an elevated console when running a Git command that needs to create symbolic links (e.g. `git pull`, `git clone`, and `git submodule update --init --recursive`). Otherwise, symbolic links may be written as normal files containing the links' target paths. [This article](https://blogs.windows.com/windowsdeveloper/2016/12/02/symlinks-windows-10/) gives more explanation.

### Cloning the Original Upstream FreeRTOS Distribution

To clone using HTTPS:

```bash
git clone https://github.com/FreeRTOS/FreeRTOS.git --recurse-submodules
```

Using SSH:

```bash
git clone git@github.com:FreeRTOS/FreeRTOS.git --recurse-submodules
```

If you have downloaded the repo without using the `--recurse-submodules` argument, run:

```bash
git submodule update --init --recursive
```

## Repository Structure

The FreeRTOS distribution contains the FreeRTOS kernel, supplementary libraries including the LTS ones, and a comprehensive set of example projects. Many libraries (including the FreeRTOS kernel) are included as Git submodules from their own Git repositories.

This repository additionally includes PIC32 application development. Refer to the corresponding project files for its exact location and build configuration.

### Kernel Source Code and Example Projects

- `FreeRTOS/Source` contains the FreeRTOS kernel source code (submoduled from [FreeRTOS-Kernel](https://github.com/FreeRTOS/FreeRTOS-Kernel)).
- `FreeRTOS/Demo` contains pre-configured example projects that demonstrate the FreeRTOS kernel executing on different hardware platforms and using different compilers.

### Supplementary Library Source Code and Example Projects

- `FreeRTOS-Plus/Source` contains source code for additional FreeRTOS component libraries, as well as select partner-provided libraries. These subdirectories contain further README files and links to documentation.
- `FreeRTOS-Plus/Demo` contains pre-configured example projects that demonstrate the FreeRTOS kernel used with the additional FreeRTOS component libraries.

## Previous Releases

[Releases](https://github.com/FreeRTOS/FreeRTOS/releases) contains older FreeRTOS releases.

## Learning FreeRTOS

For detailed and up-to-date information about FreeRTOS, including getting started guides and documentation for both new and experienced users, please refer to the official FreeRTOS website:

https://www.freertos.org/

## FreeRTOS Lab Projects

FreeRTOS Lab projects are libraries and demos that are fully functional, but may be experimental or undergoing optimizations and refactorization to improve memory usage, modularity, documentation, demo usability, or test coverage.

Most FreeRTOS Lab libraries can be found in the [FreeRTOS-Labs repository](https://github.com/FreeRTOS/FreeRTOS-Labs).

A number of FreeRTOS Lab Demos can be found in the [FreeRTOS GitHub Organization](https://github.com/FreeRTOS) by searching for "Lab" or following [this link](https://github.com/FreeRTOS?q=Lab&type=&language) to the search results.

## coreMQTT Agent Demos

The [FreeRTOS/coreMQTT-Agent-Demos](https://github.com/FreeRTOS/coreMQTT-Agent-Demos) repository contains demos to showcase use of the [coreMQTT-Agent](https://github.com/FreeRTOS/coreMQTT-Agent) library to share an MQTT connection between multiple application tasks.

The demos show a single MQTT connection usage between multiple application tasks for interacting with AWS services (including [Over-the-air-Updates](https://docs.aws.amazon.com/freertos/latest/userguide/freertos-ota-dev.html), [Device Shadow](https://docs.aws.amazon.com/iot/latest/developerguide/iot-device-shadows.html), [Device Defender](https://docs.aws.amazon.com/iot/latest/developerguide/device-defender.html)) alongside performing simple Publish-Subscribe operations.

## CBMC

The `FreeRTOS/Test/CBMC/proofs` directory contains CBMC proofs.

To learn more about CBMC and proofs specifically, review the training material [here](https://model-checking.github.io/cbmc-training).

In order to run these proofs you will need to install CBMC and other tools by following the instructions [here](https://model-checking.github.io/cbmc-training/installation.html).

## Upstream Project and Licensing

This project incorporates the upstream [FreeRTOS distribution](https://github.com/FreeRTOS/FreeRTOS) and retains the applicable upstream copyright notices and licenses. Refer to the repository and component-specific license files for exact licensing terms.
