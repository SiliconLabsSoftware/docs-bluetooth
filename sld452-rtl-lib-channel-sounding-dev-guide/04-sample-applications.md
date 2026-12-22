# Sample Applications

The sample setup consists of two types of applications, the Initiator and the Reflector. The setup uses the two-way ranging scenario. This is a connection-based measurement method where the Initiator scans for the Reflector and connects to it. After a connection is established, both the Initiator and Reflector send signals and packets to measure phase and time. The Reflector sends the measured phase and time back to the Initiator using GATT service and characteristics. The Initiator then combines all the information to calculate distance.

The Simplicity SDK (SiSDK) provides sample projects for the **CS Initiator** and **CS Reflector** devices that can be run in two modes of operation—SoC Mode and NCP Mode.

The sample projects for EFR32xG24 device can be found in Simplicity Studio.

## SoC Mode Sample Applications

In SoC mode, the Bluetooth stack and the application (including the RTL library) run on the SoC/EFR32xG24 device. SiSDK provides the following two Studio sample projects supporting this mode of operation.

- bt_cs_soc_initiator: **Bluetooth – SoC CS Initiator**
- bt_cs_soc_reflector: **Bluetooth – SoC CS Reflector**

The applications consist of software components aimed at handling CS and general BLE activities and interfacing with the RTL library to yield distance estimation. The diagram below depicts a high-level software architecture of the SoC CS Initiator and Reflector sample applications.

![software architecture](resources/sld452-image3.png?darkModeUrl=resources/sld452-image3.png) ![software architecture](resources/sld452-image4.png?darkModeUrl=resources/sld452-image4.png)

To access the projects in the Simplicity Studio, from the **Devices** perspective, select your device from the **Devices & Products Catalog**.

![screenshot](resources/sld452-image5.png?darkModeUrl=resources/sld452-image5.png)

Once the appropriate device is selected, Go to the **EXAMPLE PROJECTS & DEMOS** tab and select the latest Simplicity SDK Suite. Once you are in the **EXAMPLE PROJECTS & DEMOS** tab, use the *CS* filtering keyword to see the sample applications. Click **CREATE** to create the project.

![screenshot](resources/sld452-image6.png?darkModeUrl=resources/sld452-image6.png)

Name the project and click on **Finish**. The slcp file of the project opens in the Simplicity Studio. Click on "Open in VS Code" to open the project in the IDE.

![screenshot](resources/sld452-image36.png?darkModeUrl=resources/sld452-image36.png)

All the CS example projects supported on the BRD2606A boards are also available as pre-built demos. For quick testing, you can run the demos by clicking **RUN**. This will flash the corresponding sample application to your device.

### Bluetooth – SoC CS Reflector

The main software components of the Bluetooth SoC CS Reflector are:

- BLE Peer Manager
- CS Reflector
- CS RAS

#### Project Walkthrough

The project contains the C related files under the folder *<SDK_Folder>/bluetooth_le_middleware/common/*.

![screenshot](resources/socReflector-projectStructure.png?darkModeUrl=resources/socReflector-projectStructure.png)

The BLE Peer Manager is responsible for implementing the GAP Peripheral roles of the Reflector device. These include configuring, starting, and stopping advertising. It accomplishes these tasks through the Bluetooth stack API calls: `sl_bt_advertiser_set_timing()`, `sl_bt_legacy_advertising_start()`, and `sl_bt_advertiser_stop()`, respectively. Before advertising is started, the advertising set is created, and the advertising data is generated using `sl_bt_advertiser_create_set()` and `sl_bt_legacy_advertiser_generate_data()`, respectively. These are done in the *sl_bt_peer_manager_peripheral.c* file.

The CS Reflector component is responsible for setting the maximum CS transmission power and enabling the CS Reflector role on the device for a specific connection by calling the `sl_bt_cs_set_default_settings()` API. This component also handles CS related events: `evt_cs_security_enable_complete`, which indicates that the CS Security Enable procedure has completed, `evt_cs_procedure_enable_complete`, which indicates the start of the CS procedure by the Initiator, and `evt_cs_result`, which is triggered by the local controller when a new CS result is available. These are done in the *cs_reflector.c* file.

The CS RAS component is responsible for parsing RAS GATT messages and creating RAS GATT responses.

#### Usage

Select the **Bluetooth - SoC CS Reflector** sample application, and build and flash it to a device. For Simplicity SDK version 2025.6.x or older, this sample application requires the *bootloader-apploader* type of bootloader.

After starting up, it should be advertising with the name **CS RFLCT**. By default, the Reflector allows up to 4 connections. This value can be changed in the **Connection** software component. In multiple connection use cases, it is advised to use a longer measurement interval.

### Bluetooth – SoC CS Initiator

The main software components of the Bluetooth SoC CS Initiator are:

- BLE Peer Manager
- CS Initiator
- RTL library
- CS RAS

#### Project Walkthrough

The project contains the C related files under the folder *<SDK_Folder>/bluetooth_le_middleware/common/*.

![screenshot](resources/socInitiator-projectStructure.png?darkModeUrl=resources/socInitiator-projectStructure.png)

The BLE Peer Manager is responsible for implementing the BLE central roles of the Initiator device. This includes configuring the scanning parameters, starting/stopping the scanner, and initiating/closing a connection with a Reflector device. It achieves these by calling the Bluetooth stack APIs:  `sl_bt_scanner_set_parameters()`, `sl_bt_scanner_start()/sl_bt_scanner_stop()`, `sl_bt_connection_open()/sl_bt_connection_close()`, respectively.

The CS Initiator component is responsible for CS related activities. These include, setting the default parameters for CS transmission power and device role using `sl_bt_cs_set_default_settings()`, and ensuring that the requirements for starting a CS procedure are met.

Before a CS procedure is started:

- The CS capability exchange procedure should take place. This is done by calling `sl_bt_cs_read_remote_supported_capabilities()`. If no capability exchange has been initiated for the connection by the host and if there is no cached copy of the capabilities of the remote device, then the controller will initiate the CS capability exchange procedure.
- The connection between the peer devices must be encrypted. This is done by calling `sl_bt_sm_increase_security()`.
- The CS configuration is created and configured using `sl_bt_cs_create_config()` and `sl_bt_cs_set_procedure_parameters ()` API calls, respectively.
- The CS security information is exchanged by calling  `sl_bt_cs_security_enable()`. The Deterministic Random Bit Generator (DRBG) is seeded from security information exchanged at this step.

After these steps, the CS procedure is started using `sl_bt_cs_procedure_enable()` API call.

The CS Initiator is also responsible for handling CS related events triggered by the local controller and providing the CS procedure data to the RTL library, which then calculates the distance. These are done inside *cs_initiator.c* file.

The CS RAS component is responsible for parsing RAS GATT messages and creating RAS GATT responses.

The RTL library is responsible for doing the actual distance estimation.

#### Usage

Select the **Bluetooth - SoC CS Initiator** application, and build and flash it to the device.

The device sends the distance estimates via UART. Open a console application on the PC to see the logs:

![Console output from the initiator](resources/socInitiator-console-output.png?darkModeUrl=resources/socInitiator-console-output.png)

In the logs:
- `BT Address`: Device Address of the Reflector device.
- `Dist.`: The estimated distance value in millimeters.
- `Like.`: Measurement likeliness. The probability that the CS distance estimate is correct. High values (close to 1) typically indicate accurate estimates, while low values (closer to 0) suggest a higher likelihood of error.
- `Speed`: Speed estimate calculated from PBR measurements. Negative velocity indicates an approaching target. This metric is supported only in PBR with TRACKING_LATENCY_OPTIMIZED mode.

When a new instance is created, the logs (connection information as well as distance estimates) corresponding to that connection are prefixed by the connection handle (such as `[1]` in the image above). When there are multiple initiator instances to connect with multiple reflectors, the initiator instance that is tied to the reflector can be distinguished by the connection handle and the reflector's address. 

Note that the maximum number of connections supported by the initiator can be configured using `CS_INITIATOR_MAX_CONNECTIONS` in the SoC initiator example application.

### Channel Sounding Sequence Chart

The following sequence diagram illustrates the message exchange between the Initiator and Reflector devices, based on the implementation of our sample applications. The diagram shows the BGAPI commands and events between the controller/LL and host of both devices, and the actual PHY PDUs exchanged between the Initiator and Reflector.

![diagram](resources/sld452-image11.png?darkModeUrl=resources/sld452-image11.png)

## NCP Mode Sample Applications

The Silicon Labs Bluetooth SDK also includes NCP sample applications that support Channel Sounding. In NCP mode, the EFR32xG24 device functions as NCP target or coprocessor, working with a host controller that functions as an NCP host. The NCP host and target communicate on a serial interface using the BGAPI protocol.

Starting with Simplicity SDK 2024.6.0, a multi-role NCP architecture is introduced for Channel Sounding. This architecture allows running multiple instances with similar or different roles simultaneously. To realize this architecture, the Bluetooth SDK offers:

- An example project for NCP target, **Bluetooth - NCP CS** (bt_ncp_cs)
- A host example for the NCP host, **Bluetooth - CS Host** (bt_cs_host)

In multi-role NCP architecture, the Bluetooth stack and RTL library are run on the SoC, whereas the application is run on the host machine.

![Software architecture of the multi-role NCP application](resources/sld452-image18.png?darkModeUrl=resources/sld452-image18.png)

Key features of the multi-role NCP architecture:

- As the name suggests, this architecture allows multiple instances* to run with different CS roles; that is, Initiator and Reflector roles.
- The Initiator and Reflector roles are integrated on the NCP target side. As a result, the host application can act as a Reflector, an Initiator, or both.
- The distance estimation is done on the NCP target, and only the measurement results are sent to the host using CS specific BGAPI commands, thereby reducing the load on the serial communication.

*Up to 4 simultaneous connections are supported. This means that the number of instances (Initiator and Reflector combined) cannot exceed 4.

### NCP Interface

The NCP provides a high-level interface to the host application. The host can configure, start a Reflector, or Initiator instance on the NCP target by calling `sl_bt_user_cs_service_message_to_target()`.

Any asynchronous CS event triggers an `sl_bt_evt_user_cs_service_message_to_host_id` event on the host. The host then parses this event to extract the specific CS event, which can be:

- CS result
- CS Log data from RTL, Initiator, or Reflector
- Error events

This occurs in `app.c` file of `bt_cs_host` project.

### Building the Multi-Role NCP Projects

For the target, in Simplicity Studio Launcher perspective, select the **Bluetooth - NCP CS**, and build and flash it to the board. For SiSDK 2025.6.x or older, this sample application requires the *bootloader-uart-bgapi* type of bootloader.

Prerequisite to build Host application if building for Windows system:

1. Download and install MSYS2: [https://www.msys2.org/](https://www.msys2.org/).

2. Open the Mintty Bash shell and make sure to start the 64-bit MinGW environment (mingw64.exe). The 32-bit version of MSYS2 is not supported for the build process.

   ![screenshot](./resources/sld452-image35.png)

3. Install `gcc`.

    ```C
    pacman -S make mingw-w64-x86_64-gcc
    ```

4. In the MinGW-64 terminal, build the host application by using the make command, as described in the following steps.

To build the Host application:

1. In Simplicity Studio 6, go to the **Devices** tab. Under **Target Device**, select **Part**, and then select the operating system used by the host, such as Windows, Linux, or MacOS.

    ![studio6 select os](resources/sld452-studio6-select-os.png)

2. From the **Example Projects & Demos** menu, create a new **Bluetooth - CS Host** project 

    ![studio6 host app generation](resources/sld452-studio6-host-app-generation.png)

3. Go to the project directory and build the project by running the following command:
    ```C
    make -f bt_cs_host.Makefile
    ```
4. The build output is created in the *build/debug/* directory within the project directory.

### Running the Multi-Role NCP Host Application

The generated build output can be used using the following command (The `.exe` file name extension applies only to Windows):

`$ bt_cs_host.exe -t <tcp_address> | -u <serial_port> [-b <baud_rate>] [-f] [-l <log_level_filter>] [-m <cs_mode>] [-R <max_reflector_instances>] [-I <max_initiator_instances>] [-F <reflector_ble_address>] [-r] [-w] [-o] [-h]`

| Options |    Description         |
|----------|-------------|
| -t | :para[Target TCP/IP connection parameters (if WSTK is connected via Ethernet).] :para[<address\> IP address of the WSTK board.] |
| -u | :para[Target USB serial connection parameter (if WSTK is connected via USB).] :para[<serial_port\> COM port (Windows) or device file (POSIX) to be opened.] |
| **Optional Parameters** |  **Description**           |
| -b | :para[Baudrate can be given if the connection is established via serial port.] :para[<baud_rate\> Baud rate of the serial connection (default: 115200).] |
| -f  | Disable flow control (RTS/CTS), default: enabled |
| -l | :para[Application log level filter.] :para[<level\>: Integer representing log level.] :para[0: Critical.] :para[1: Critical, error.] :para[2: Critical, error, warning.] :para[3: Critical, error, warning, info (default).] :para[4: Critical, error, warning, info, debug.] |
| -m  | :para[CS main mode] :para[<cs_main_mode\>: number corresponding to CS main mode, default: 2, PBR] :para[1: RTT] :para[2: PBR.] |
| -M  | :para[CS submode] :para[<cs_sub_mode\>: number corresponding to CS submode, default: No sub mode] :para[1: RTT] :para[255: no submode] :para[Note: Only main mode = PBR, submode = RTT supported now] |
| -R | :para[Maximum number of reflector instances.] :para[<max_reflector_instances\>: 0 to 4 (default: 1).] |
| -I | :para[Maximum number of initiator instances] :para[<max_initiator_instances\>: 0 to 4 (default: 1).] |
| -F  | :para[Enable reflector BLE address filtering.] :para[<reflector_ble_address\> e.g -F 68:12:EF:34:18:AB or 6812EF3418AB] |
| -w | Use wired antenna offset. |
| -o | :para[Object tracking mode, default: 0] :para[<o\>] :para[0: Moving object tracking (up to 5 km/h).] :para[1: Stationary object tracking.] :para[2: Moving object tracking fast (TRACKING_LATENCY_OPTIMIZED)] |
| -p | :para[Pre-set parameters for channel map selection, default: 2 (`CS_CHANNEL_MAP_PRESET_HIGH`)] :para[<p\>]  :para[1: `CS_CHANNEL_MAP_PRESET_MEDIUM`] :para[2: `CS_CHANNEL_MAP_PRESET_HIGH`] :para[3: `CS_CHANNEL_MAP_PRESET_CUSTOM`] |
| -a | :para[Antenna configuration index for antenna switching, default: 7] :para[0 : Single antennas on both sides] :para[1 : Dual antenna initiator & single antenna reflector] :para[4 : Single antenna initiator & dual antenna reflector] :para[7 : Dual antennas on both sides] |
| -q | :para[Antenna usage for CS SYNC packets, default: 0xFE (`CS_SYNC_SWITCHING`)] :para[1 : use antenna ID1 only] :para[2 : use antenna ID2 only] :para[0xFE : Switching between antennas for each channel] |
| -s | :para[Optimized procedure scheduling] :para[<o\>] :para[0: Optimized for frequency update] :para[1: Optimized for energy consumption] :para[2: Custom] :para[Note: Default is frequency optimized procedure scheduling] |
| -T | :para[Enable RTT trace including BGAPI messages and RTL log] :para[Note that the RTT blocks the target if no client is connected.] |
| -P | :para[Use 1M connection PHY] :para[Note: Default is 2M] |
| -h | Displays the help menu. |

![image](resources/sld452-csHostApp.png?darkModeUrl=resources/sld452-csHostApp.png)

## Code Size

Compile-time code and memory allocation can be checked with `arm-none-eabi-size` and `arm-none-eabi-objdump`.
The following sizes were measured with the out-of-box CS applications. The Heap High Watermark in the table below corresponds to the highest heap usage when one Channel Sounding connection is active on the out-of-box CS applications:

:::custom-table{width=30%,10%,15%,10%}
| **Application**         | **Flash (B)** | **Static RAM (B)** | **Heap High Watermark (B)** |
|--------------------------|---------------|--------------------|---------------------------|
| `bt_cs_soc_initiator`    | 391,472       | 38,188             | 29,808                   |
| `bt_cs_ncp`              | 457,212       | 58,460             | 32,424                   |
| `bt_cs_soc_reflector`    | 292,776       | 37,944             | 39,656                   |
:::

*Flash = text+data (code and initialized data image).
Static RAM = .data + .bss + .stack + RAM-resident code/data.
Heap High Watermark = Highest heap usage recorded for the given test case*

Run-time heap usage is use-case specific. To monitor application heap usage, refer to the [Memory Manager API](https://docs.silabs.com/gecko-platform/latest/platform-service/memory-manager). For guidance on optimizing
resource usage, see the respective application's README.

## CPC Support

The CS Initiator sample application also supports the CPC over NCP feature. For details about how to add the CPC interface to the project refer to [Using NCP with CPC](https://docs.silabs.com/bluetooth/latest/bluetooth-network-coprocessor-mode/). This covers the basic setup of the host application on a standard Linux system. It is also possible to use OpenWRT based systems as a host. Contact Silicon Labs for a sample setup and instructions.
