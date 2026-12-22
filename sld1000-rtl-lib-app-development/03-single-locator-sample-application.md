# Single Locator Sample Application

Locators are much more complicated than asset tags. They control an array of antennae (not a single antenna), they must precisely sample the incoming signal, and optionally must also calculate the angle values from the received signal. Because of the limited capabilities of the EFR32, all the locator sample applications supported in Bluetooth SDK v3.x work in NCP (Network Co-Processor) mode, meaning that the Bluetooth stack runs on the EFR32 (NCP target) and the application runs on a host (MCU or PC).

The Bluetooth SDK v3.x provides one sample project for the EFR32 NCP AoA locator target (**Bluetooth AoA - NCP locator**) and one sample app for a locator host (***bt\_aoa\_host\_locator***). The NCP target sample project can be found in Simplicity Studio, and the host sample app can be found in the SDK folder inside \<SDK Installation location\>*app/bluetooth/example\_host*. The default Windows SDK installation locations are:

GSDK 3.x: *C:\|SiliconLabs\|SimplicityStudio\|v5\|developer\|sdks\|gecko\_sdk\_suite\|\<version\>*

GSDK 4.0 and higher: *C:\|Users\|\<NAME\>\|SimplicityStudio\|SDKs\|gecko\_sdk*

While the NCP AoA locator application is unified for all variants (connection-based, connectionless and Silicon Labs proprietary), the locator host should be configured with the right CTE mode during runtime.

![AoA Locator](./resources/sld1000-image5.png)

The physical interface between the AoA locator host and NCP AoA locator can be either virtual COM port over USB (VCOM) or TCP/IP. In the latter case, the WSTK with the antenna board can be decoupled in space from the host if the host can reach the NCP AoA locator using its IP address.

## NCP AoA Locator Sample Application

The Bluetooth SDK v3.x provides the ***Bluetooth AoA - NCP locator*** example project to support an NCP AoA locator that can receive and sample CTEs transmitted by asset tags.

The NCP AoA locator (EFR32) is responsible for:

- Running the Bluetooth stack

- Enabling the CTE receiver feature

- IQ sampling

- Antenna switching

- Mirroring the BGAPI interface to UART

The CTE receiver feature is enabled automatically by installing the *AoA Receiver* components, which is default in the **Bluetooth AoA - NCP locator** project.

Also, the **Bluetooth AoA - NCP locator** project has two main additional components:

- **Periodic Advertising Synchronization**: enables the periodic advertising synchronization feature.

- **RAIL Utility, AoX**: supports antenna pin configuration.

**To test the NCP AoA locator application:**

1. Create Bluetooth AoA - NCP locator project in Simplicity Studio 5.

2. Build the project.

3. Flash it to an EFR32xG22 device with an antenna array (that is, to a Silicon Labs Direction Finding board).

4. The sample does not contain a bootloader. By default, a new device is factory-programmed with a bootloader. If you have a new device, haven’t cleared the bootloader region for your part or have a supported bootloader image already flashed on your device, you do not need to flash a bootloader. Once you have installed a bootloader image, it remains installed until you erase the device. If you need to load a bootloader, select an example, such as **SPI Flash Storage Bootloader (single image)**, and build it and flash it as described above. For more information about the Gecko Bootloader, see [Silicon Labs Gecko Bootloader User’s Guide for GSDK 4.0 and Higher (series 1 and 2 devices)](https://docs.silabs.com/mcu-bootloader/latest/bootloader-user-guide-gsdk-4/) or [Silicon Labs Gecko Bootloader User’s Guide for Series 3 and Higher](https://docs.silabs.com/mcu-bootloader/latest/bootloader-user-guide-series3-and-higher/).

## Single AoA Locator Host Application

The AoA locator host application is responsible for:

- Controlling the stack, for example to find tags, connect to them, sync on periodic advertisings, and so on.

- Initializing a buffer for IQ samples, and receiving the IQ samples from the stack.

- Using the RTL library to calculate angles from the IQ samples (optional).

- Publishing of angle/IQ reports, and subscription of config and correction topics to the MQTT broker.

The AoA locator relies on several software components to accomplish the above-mentioned tasks. The main software components that characterize the operation of the AoA locator are ***aoa\_angle*** and ***aoa\_cte***. The aoa_angle software component is responsible for feeding the raw IQ samples to the RTL library and calculate the angle values.  On the other hand, the aoa_cte component handles the implementation of different CTE receiving modes—connection, connectionless, and Silabs modes. The type of CTE mode can be set at runtime via MQTT, without recompiling or restarting the application manually.

### Connection Based CTE Receiving Locator Host

In a connection based CTE mode, the locator must:

- Find a connectable advertising tag with a CTE service.

- Connect to the asset tag.

- Discover the GATT database.

- Enable CTE using the Constant Tone Extension Enable characteristic.

- Send a CTE request and receive a CTE response.

- Collect and convert IQ samples into common IQ report format.

Once the IQ report is available, the angle is calculated and published to the MQTT broker using the `aoa_cte_on_iq_report()` callback. These are all done in the `cte_conn.c` file found in the ***app/bluetooth/common\_host/aoa\_cte*** directory.

In the background, the `aoa_cte_on_iq_report()` calls the `aoa_calculate()` API, which leverages the RTL library to calculate the angle. The angle data is then published to the MQTT report by calling `mqtt_publish()`. These are done in the `app.c` file of the ***bt\_aoa\_host\_locator*** sample project.

### Connectionless CTE Receiving Locator Host

CTEs can also be received in connectionless mode using Bluetooth periodic advertisements. In this case, the locator must:

- Find the asset tag with a CTE service by its advertisement.

- Sync on the periodic advertisement.

- Enable CTE receiver in connectionless mode using periodic advertising.

- Collect and convert IQ samples into a common IQ report format.

Once the IQ report is available, the angle is calculated and published to the MQTT broker using the `aoa_cte_on_iq_report()` callback. These are all done in the `cte_conn_less.c` file found in the ***app/bluetooth/common\_host/aoa\_cte*** directory.

In the background, the `aoa_cte_on_iq_report()` calls the `aoa_calculate()` API, which leverages the RTL library to calculate the angle. The angle data is then published to the MQTT report by calling `mqtt_publish()`. These are done in the `app.c` file of the **bt\_*****aoa\_host\_locator*** sample project.

### Silabs Proprietary CTE Receiving Locator Host

CTEs can also be received in extended advertising using Silabs mode. In this approach, the locator must:

- Find the asset tag by its advertisement.

- Enable receiving CTE in Silicon Lab’s enhanced mode.

- Collect and convert IQ samples into common IQ report format.

Once the IQ report is available, the *angle* is calculated and published to the MQTT broker using the `aoa_cte_on_iq_report()` callback. These are all done in the `cte_silabs.c` file found in the ***app/bluetooth/common\_host/aoa\_cte*** directory.

In the background, the `aoa_cte_on_iq_report()` calls the `aoa_calculate()` API, which leverages the RTL library to calculate the angle. The angle data is then published to the MQTT report by calling `mqtt_publish()`. These are done in the `app.c` file of the ***bt\_aoa\_host\_locator*** sample project.

## Building the Single AoA Locator Host Sample Application

### Exporting AoA Locator Example Project

Before starting to work with the AoA host example, Silicon Labs recommends that you generate the project using the export feature of the makefile. This feature allows coping all the files that belong to the project into the **export** folder. After the project files are exported, the export directory will be your working directory that is completely detached from the GSDK but has the same folder structure inside.

To generate your AoA locator host project into the export directory, open a terminal and change to the ***example\_host/bt\_aoa\_host\_locator*** directory.

```C
cd $GSDK_DIR/app/bluetooth/example_host/bt_aoa_host_locator
```

Now call the following command:

```C
make export
```

Custom export folders can be specified using the `EXPORT_DIR` variable.

```C
make export EXPORT_DIR=/my/custom/export/path
```

The benefits of exporting are twofold. First, the changes to the source code during development will not affect the GSDK content. Second, multiple instances can coexist, for example, for testing different variants. In addition, with the exported folder, it is clear at glance which files belong to the project.

### Building AoA Locator on Windows

At the moment, the only supported build environment on Windows is MinGW-64. The makefiles make sure that the gcc is used with a proper prefix (**x86\_64-w64-mingw32-**). The recommended build environment on Windows is **MSYS2**.

1. Download and install MSYS2: [https://www.msys2.org/](https://www.msys2.org/).

2. Open the Mintty bash. Make sure to start Mingw-w64 64 (**mingw64.exe**) when launching Mintty. 32-bit versions of MYSYS2 will not work.

   ![screenshot](./resources/sld1000-image6.png)

3. Install `gcc`.

    ```C
    pacman -S make mingw-w64-x86_64-gcc
    ```

4. Install mosquito library with the same prefix as the `gcc`.

    ```C
    pacman -Sy mingw-w64-x86_64-mosquitto
    ```

To build the project:

- Change to the exported project directory

    ```C
    cd ~/export/app/bluetooth/example_host/bt_aoa_host_locator
    ```

- Build the project using the make command.

### Building AoA Locator on Linux

The RTL library is built for Ubuntu 18 LTS 64-bit. The makefile is written so that it recognizes the Linux environment and automatically uses the Linux version of the RTL library.

To build the project:

- Install mosquitto library if it’s not installed yet.

    ```C
    sudo apt install libmosquitto-dev
    ```

- Change to the exported project folder.

    ```C
    cd ~/export/app/bluetooth/example_host/bt_aoa_host_locator
    ```

- Build the project using the make command.

### Building AoA Locator on Embedded Linux

Cross compilation is not supported in the makefiles. Instead, there is a build target called `export` that collects all the dependencies from the Bluetooth SDK into a folder called **export** created next to the makefile. Then the **export** folder should be copied to the target Cortex-A device and compiled there. Perform the following steps from the host computer with the Bluetooth SDK installed:

- Change to the ***example\_host/bt\_aoa\_host\_locator*** directory.

    ```C
    cd $GSDK_DIR/app/bluetooth/example_host/bt_aoa_host_locator
    ```

- Export GSDK files.

    ```C
    make export
    ```

- Copy exported GSDK files to the home folder of the target Cortex-A device (for example, Raspberry Pi).

    ```C
    scp -r export pi@raspberrypi.local:~
    ```

- Start SSH connection with Raspberry Pi.

    ```C
    ssh pi@raspberrypi.local
    ```

- Install mosquitto libraries if it's not installed yet.

    ```C
    sudo apt install libmosquitto-dev
    ```

- Change to the exported project folder

    ```C
    cd ~/export/app/bluetooth/example_host/bt_aoa_host_locator
    ```

- Build the project using the make command.

## AoA Locator Configuration

The AoA locator configuration is an important step in angle estimation. The host application, of course, can be started without a configuration when using the default settings with Silicon Lab’s dual polarized antenna board (i.e BRD4191A). In all other cases, modifying the configuration before or during runtime becomes mandatory.

The SDK host example project provides a template JSON config file *locator\_config.json* inside the **config** folder. The host application can parse the config JSON passed through CLI input. The file has a simple JSON format containing key/value pairs of different configuration option, including the antenna type (mode), CTE configuration, angle estimation parameters, the allowed list of tags, and angle masks.  A prototype of a single locator’s configuration is shown below.

```C
{
    "version": 1,
    "aoxMode":"SL_RTL_AOX_MODE_REAL_TIME_BASIC",
    "antennaMode":"SL_RTL_AOX_ARRAY_TYPE_4x4_DP_URA",
    "antennaArray":[0,1,2,3,4,5,6,7,8,9,10,11,12,13,14,15],
    "angleFiltering":true,
    "angleFilteringWeight":0.6,
    "angleCorrectionDelay":3,
    "cteMode":"SILABS",
    "cteSamplingInterval":3,
    "cteLength":20,
    "slotDuration":1,
    "reportMode":"ANGLE",
    "allowlist":[
       "ble-pd-AAAAAAAAAAAA",
       "ble-pd-BBBBBBBBBBBB"
    ],
    "azimuthMask":[
       {
          "min":0.0,
          "max":10.0
       },
       {
          "min":20.0,
          "max":30.0
       }
    ],
    "elevationMask":[
       {
          "min":0.0,
          "max":10.0
       },
       {
          "min":20.0,
          "max":30.0
       }
    ]
}
```

### Antenna Mode

The **antennaMode** specifies the type of antenna array board supported by the RTL library. The default antenna type is SL_RTL_AOX_ARRAY_TYPE_4x4_DP_URA — Silicon Lab’s 4x4 dual polarized antenna array (i.e BRD4191A). Refer to the [API reference manual](/bluetooth/{build-docspace-version}/rtl-lib-api/sl-rtl-aox) for all other antenna types/modes supported by the RTL library.

### Antenna Array

The **antennaArray** defines the antenna switching sequence according to the antenna numbers shown on the board, with index starting from 0. To understand the relation between the antenna switching sequence and the board’s pin logic, refer to [A Silicon Labs Dual Polarized Antenna Array Board (BRD4191A)](./05-silicon-labs-dual-polarized-antenna-array-board-brd4191a.md).

### CTE Mode

The **cteMode** determines the type of CTE receiving mode of the locator. The default CTE mode is SILABS. To track asset tags transmitting CTE in other modes, you must set the value of this config parameter accordingly. Set this attribute to:

- CONN for connection based CTE mode.

- CONN_LESS for connectionless CTE mode.

### Report Mode

The **reportMode** determines whether the host application calculates angle or publishes the raw IQ data received from the NCP target directly to the MQTT broker. The default report mode is ANGLE.

The report mode is an important configuration parameter especially if you want to use your own custom algorithm to calculate angle from raw IQ data. In this case, enable IQ sample report mode using IQREPORT value for this parameter.

### Allowed List

The **allowList** tells the locator the list of asset tags to track. This improves the performance of the system by searching only asset tags that are only in the list.

Note that the template config JSON file has pseudo addresses of tags for the allowed list. If you start the host application using the config option, please make sure that you have modified the list with the right addresses of your tags. You can also empty the “allowList” like below to track every tag that the locator can find.

```C
"allowList":[
  ]
```

### Angle Masks

The **azimuth and elevation masks** in the locator’s config file tell the estimator in which range NOT to search for the tag. For instance, if a locator is next to a wall, and the asset tag is to be searched in the room, then the locator should look for an azimuth Angle of Arrival in a 180° range instead of a 360° range. Similarly, if the locator is in the corner, it may be enough to search in a 90° angle range only. This improves both reliability and computation time. When the azimuth and elevation masks are configured, the RTL lib will set the weighting of the angle values inside the masked region to zero and will not return values inside the masked region. Instead, it chooses the next highest value outside the masked region. A locator may have more than one angle masks, for both azimuth and elevation.

The azimuth and elevation masks are independent of the coordinate system and are related to angle directions of each individual boards. 0°, 45°, 90°, 135°, 180°, -135°, -90°, and -45° directions are indicated on the antenna array board. Once you place the board, you can easily tell in which direction you want to search for the tag. Consider the following setup where the blue area is the desired tracking space. The red lines on the locators indicate the masked regions where the estimator will not search for the tag.

![Azimuth mask configuration](resources/sld1000-image7.png)

For this setup, the config files for each locator should look like the following:

***config\_locato1.json***

```C
{
   "azimuth_mask": {
       "min": -180.0,
       "max": 0.0
   }
}
```

***config\_locato2.json***

```C
{
   "azimuth_mask": {
       "min": -180.0,
       "max": 90.0
   }
}
```

***config\_locator3.json***

```C
{
   "azimuth_mask": {
       "min": -90.0,
       "max": 90.0
   }
}
```

Note that the template config JSON file contains a range of azimuth and elevation angle mask values. If you start the host application using the config option, please make sure that you have modified the values according to your need. You can also empty the arrays as below to track the tags on a full range.

```C
"azimuthMask":[
   ],
   "elevationMask":[
   ]
```

### Angle Correction Time Out and Angle Correction Delay

These parameters control the logic for how long the corrections from the angle feedback feature of the positioning host last after issuing one. Refer to [Running the Positioning Sample App](./04-positioning-sample-application.md#running-the-positioning-sample-app) to learn more about the angle feedback mechanism.

The **angleCorrectionTimeOut** value indicates that the angle correction will be cleared if angleCorrectionTimeOut amount of IQ reports are received without receiving a new correction message.

The **angleCorrrectionDelay** value indicates that the correction values with a sequence number more than angleCorrectionDelay apart from the last report are considered outdated and will be ignored.

The angle parameters, including angle filtering, correction timeout, etc, override the default values of the corresponding configuration parameters defined in *app/Bluetooth/common\_host/aoa\_angle/aoa\_angle\_config.h.*

The locator configuration can also be defined with the visual tool *AoA Analyzer*, provided in Simplicity Studio. The purpose of AoA Analyzer is twofold:

- It can create a configuration file without the need to manually edit the .json file, to ease the configurations process.

- It can apply the configuration for a single locator board and run the RTL library to estimate angles from the incoming data (without the need of running any host sample application).

To learn more about AoA Analyzer, refer to [Using the Bluetooth® Direction Finding Tool Suite](/shared-content/{build-docspace-version}/using-bluetooth-direction-finding-tool-suite). Note that the locator configuration file created by the AoA Analyzer must be exported to be compatible with the host applications, as described in the same document.

## Updating AoA Locator Configuration Through MQTT

The whole configuration file or specific configuration parameters of the AoA locator host application can be updated through MQTT on the fly without rebuilding and rerunning the application. This is done by publishing the configuration update with the specific **config** topic that the broker can use to forward the message to interested subscribers.

The AoA locator subscribes to two configuration topics, which can be used to update configuration changes during runtime. The formats of these topics are:

- `silabs/aoa/config/<locator_id\>`

- `silabs/aoa/config`

The `silabs/aoa/config/<locator_id\>` topic can be used when configuring just one locator, whereas the `silabs/aoa/config` topic can be used to configure more than one locator in a multi-locator setup.

## Running a Single AoA Locator Host Sample Application

After the project is built, an executable file `bt_aoa_host_locator.exe` is generated inside the **exe** folder. Run the application using the following command:

```C
bt_aoa_host_locator -t <address> | -u <serial_port> [-b <baud_rate>] [-m <address>[:<port>]] [-f <handshake>] [-c <config>]
```

Options:

`-t` Target TCP/IP connection parameters (if WSTK is connected via Ethernet).

    `<address>` IP address of the WSTK board.

`-u` Target USB serial connection parameter (if WSTK is connected via USB).

    `<serial_port>` COM port (Windows) or device file (POSIX) to be opened

Optional parameters:

`-b` Baud rate can be given if the connection is established via serial port.

    `<baud_rate>` Baud rate of the serial connection (default: 115200)

`-m` MQTT broker connection parameters.

    `<address>` Address of the MQTT broker (default: localhost)
    
    `<port>` Port of the MQTT broker (default: 1883)

`-f` Target flow control.

    `<handshake>`: 0/1 (disabled/enabled). (default: 1)

`-c` Locator configuration file. It contains the locator configuration parameters.

    `<config>`: Path to the configuration file. An example config file is provided in *bt\_aoa\_host\_locator/config/locator\_config.json*.

If you are using the MQTT Explorer to monitor the MQTT messages on your PC, make sure the port and host are configured as shown in the following figure:

![MQTT Explorer Configuration](resources/sld1000-image8.png)

The MQTT topic for the angle/iq data has the format `silabs/aoa/<reportMode>/<locator_id>/<tag_id>`. The `locator_id` and `tag_id` are formed as `ble-<ADDRESS_TYPE>-<BLE_ADDRESS>`, where `<ADDRESS_TYPE>` is either `sr` (for static random) or `pd` (for public device). `<BLE_ADDRESS>` is the 6-byte address without any separators, strictly using UPPERCASE letters.

Regardless of the CTE receiving mode, the AoA host application provides a common interface for the angle data structure to the MQTT broker. A prototype of the angle data looks like:

```C
{
   "azimuth":60.0,
   "azimuth_stdev":5.0
   "elevation":120.0,
   "elevation_stdev":10.0
   "distance":2.5,
   "distance_stdev":0,
   "sequence":123
}
```

When IQREPORT mode is enabled, the MQTT message containing the raw IQ data looks like:

```C
{
   "channel":13,
   "rssi":-50,
   "sequence":123,
   "samples":[23, 105, 106, -10, 2, -108, ...]
}
```

**To test the AoA locator host sample application:**

1. Flash a tag device (such as a Thunderboard BG22) with a bootloader and:

   - Connection-based sample app as described in [Connection-Based Asset Tag Sample Application](./02-bluetooth-aoa-soc-asset-tag.md#connection-based-asset-tag-sample-application) to test CONN mode.

   - Connectionless sample app as described in [Connectionless Asset Tag Sample Application](./02-bluetooth-aoa-soc-asset-tag.md#connectionless-asset-tag-sample-application) to test CONN_LESS mode.

   - Silabs sample app as described in [Silicon Labs Enhanced (Silabs proprietary) Asset Tag Sample Application](./02-bluetooth-aoa-soc-asset-tag.md#silicon-labs-enhanced-silabs-proprietary-asset-tag-sample-application) to test SILABS mode.

2. Flash a NCP AoA locator board with the antenna array attached to a WSTK (such as BRD4191A) with a bootloader and the NCP AoA locator firmware as described in [NCP AoA Locator Sample Application](#ncp-aoa-locator-sample-application). Refer to the [Direction Finding Solution Guide](/bluetooth/{build-docspace-version}/direction-finding-solution-guide) to learn how to program BRD4191A using Simplicity Studio 5.

3. Make sure you have the correct build environment: [Building the Single AoA Locator Host Sample Application](#building-the-single-aoa-locator-host-sample-application).

4. Make sure you have installed Mosquitto MQTT broker: [Prerequisites](01-introduction.md#prerequisites).

5. Navigate to the `export/app/bluetooth/example_host/bt_aoa_host_locator/exe` folder.

6. Attach the WSTK to the PC and find the port number of the virtual COM port over JLink, for example by opening a terminal program that lists serial ports:

   ![screenshot](./resources/sld1000-image9.png)

7. Start the host application from a command line with the COM port number, for example: `./bt_aoa_host_locator -u COM57`.

8. Alternatively, connect to your WSTK via Ethernet and start the application using its IP address, for example, `./bt_aoa_host_locator -t 192.168.1.2`.

9. If the application gets stuck at the beginning, push the reset button on the WSTK.

10. If the application exits at the beginning with an MQTT error, make sure that the mosquitto service is running in the background. For example, on Windows:

    a. Open the Task Manager.

    b. If you see the simplified view, click **More details**.

    c. Open the **Services** tab.

    d. Find the mosquitto service.

    e. If it is stopped, right-click it, and click **Start**. If it is running, right-click it, and click **Restart**.

11. Open MQTT Explorer for a structured overview of the MQTT messages (angle data). Now you should see something like this:

    ![screenshot](./resources/sld1000-image10.png)

    Note that steps 7 and 8 start the application using the default settings. By default, the host application starts the locator using SILABS CTE mode. If you want to test other CTE modes, you can do so on the fly through the MQTT broker using the config topic, without recompiling or restarting the application. Alternatively, you can modify the config JSON file according to your need, and start the application using the config option like this: `./bt_aoa_host_locator -u COM57 -c ../config/locator_config.json`.

12. Now, try updating the configuration of your locator by modifying any config parameters you want to see take effect. You can do so easily using the MQTT Explorer “Publish” window. For example, when testing the connection-based CTE, change the CTE mode to CONN, simply by publishing the following MQTT message using the `silabs/aoa/config/<locator_id>` topic.

    ![screenshot](./resources/sld1000-image11.png)

Note that the Silicon Labs proprietary approach supports scalability up to hundreds of asset tags. This approach uses the proprietary Silicon Labs CTE protocol, which improves the scalability and has low memory consumption on the AoA receiver, even with hundreds of tags. In practice this approach can support an unlimited number of tags, although a large number of tags may result in collisions on the advertising channels.

In contrast, the Connection-based and Connectionless standard solutions need more memory for the stack to keep information related to the connection status and periodic advertising syncs, respectively. Also, establishing connections or periodic advertising syncs can be time consuming, and therefore puts an absolute limit on the number of tags (about 1-50 tags on a xG22 device).

When tracking more than one tag, it is strongly recommended to disable application debug logging, as it can accumulate latencies and significantly impact the system’s real-time tracking performance.

To disable the logs, open `app_log_config.h` in *\<SDK Installation Location\>\|app\|bluetooth\|common\_host\|app\_log\|config* and make the following change:

```C
#define APP_LOG_ENABLE      0
```

The RTL also provides IQ sample quality analysis report. The sample quality is indicated as a jitter if there is huge deviation on the antennas’ signal level between snapshots. The feature is disabled by default. To enable the feature, change the log level filter to debug level in `app_log_config.h`.

```C
#define APP_LOG_LEVEL_FILTER_THRESHOLD              APP_LOG_LEVEL_DEBUG
```

It is recommended to enable IQ sample quality analysis only for debugging purpose as it could have performance implications on the host machine.

In addition, when tracking more than one tag, it is important to increase the CTE advertising interval from the default value (which is 20 ms) to at least 100 ms to prevent the locator’s UART from being congested, and more importantly avoid packet collisions. The advertising interval can be changed using the project configurator via *Bluetooth \> GATT \> Constant Tone Extension GATT Service (Silabs proprietary)* and changing the value from 32 to 160.

![Configuring Silicon Labs CTE advertising interval](./resources/sld1000-image12.png)
