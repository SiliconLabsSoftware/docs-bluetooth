# Simplicity Studio Channel Sounding Analyzer

Channel Sounding Analyzer (CSA) is an interactive tool designed for measurement visualization, data analysis, and troubleshooting. The tool can be accessed through Simplicity Studio’s Tools menu.

In Simplicity Studio, click **Tools** and select  **Channel Sounding Analyzer**.

![screenshot](resources/sld452-image20.png?darkModeUrl=resources/sld452-image20.png)

>**Note**: CSA works with a Channel Sounding enabled radio board (Ex: BRD2606A or BRD4335A) that is programmed with **Bluetooth – NCP CS**. Another Channel Sounding enabled radio board should be programmed with the **Bluetooth - SoC CS Reflector** demo to perform ranging between the two devices. Ensure serial access and file-saving permissions are available for recording.

## Using the Analyzer

The toolbar contains menu (1), layout (2), manual (3), and logging controls (4). The side panel contains initiator information (5), the connection button (6), and discovered reflectors (7).

![Analyzer main window](resources/main-light.png?darkModeUrl=resources/main-dark.png)

### Connecting the Initiator

1. Connect the NCP board to the computer with a USB cable.
2. When CSA is opened, the Connection Manager opens as shown below. If not visible, click the connection button in the side panel of CSA to open the Connection Manager.
3. Choose **Direct USB** for local devices or **Simplicity Device Manager** for device selection, supported-board filtering, and remote access.
4. Select the initiator and connect.

    ![Direct USB connection](resources/cm1-light.png?darkModeUrl=resources/cm1-dark.png)

    ![Simplicity Device Manager connection](resources/cm2-light.png?darkModeUrl=resources/cm2-dark.png)


### Scanning and Connecting To Reflectors

Once a serial connection has been established to the initiator, the initiator will automatically start scanning for reflectors.

1. Each **Discovered Reflectors** row shows the Bluetooth connection state (1), Reflector ID (2), connect/disconnect action (3), and record/stop action (4).

    ![Discovered reflector controls](resources/ref1-light.png?darkModeUrl=resources/ref1-dark.png)
2. To connect to a reflector, click the connect symbol next to the discovered reflector. This will establish a BLE connection between the initiator and reflector.
3. Maximum number of reflectors supported on the NCP device can be configured using the **Maximum reflectors** field. Make sure to disconnect reflectors before lowering the limit below the connected count.

    ![Maximum reflector count](resources/ref3-light.png?darkModeUrl=resources/ref3-dark.png)

>**Note**: New connections are disabled when the maximum number of reflectors are already connected. See [Multi-Connection CS](./05-cs-capabilities-and-configurability.md#multi-connection-cs).

### Configuring the CS Procedure

Once a connection has been established between the initiator and reflector, a new window will open containing all the relevant CS configurations.

![PBR reflector settings](resources/ref-connect-dialog-pbr-light.png?darkModeUrl=resources/ref-connect-dialog-pbr-dark.png)

![RTT reflector settings](resources/ref-connect-dialog-rtt-light.png?darkModeUrl=resources/ref-connect-dialog-rtt-dark.png)

For initial testing, the following parameters are essential:

1. `Channel Sounding mode`: The CS mode used for ranging
2. `Algorithm mode`: The algorithm used for distance calculation
3. `Presets`: Different configuration presets:
   - `High`: 72 channels, and optimized procedure configuration.
   - `Medium`: 37 channels, and optimized procedure configuration.
   - `Custom`: No preset. This enables the user to specify custom values for the channel map and procedure configurations.
4. `Submode`: Enable or disable RTT submodes
5. `Diagnostic data`: Enables plotting of raw IQ-data
6. `Free run`: Enable or disable free running mode
7. `Optimization`: Use predefined connection and procedure intervals, optimized for update frequency or energy consumption.

To get started, it is recommended to use default settings. Click **Ok** to start the CS procedures. The graph displaying distance estimate starts automatically.

### Exploring the UI

- Use the layout icon (1) to change the chart grid (2). Click an empty cell (3), select the reflector and chart type in **Add new chart**, then click **OK**. The UI has multiple configurations enabling you to explore and verify CS performance:

    ![Chart layout controls](resources/layout-light.png?darkModeUrl=resources/layout-dark.png)

    ![Add new chart dialog](resources/chart-selector-light.png?darkModeUrl=resources/chart-selector-dark.png)

- The header identifies the chart (1) and reflector (2). Available types depend on received results and include **Distance estimation**, **Raw Distance estimation**, **Likeliness**, **Distance display**, **Velocity**, and **Static Distance**. Connect a reflector and wait for results if no chart data is available.

    ![Chart controls](resources/chart-base-light.png?darkModeUrl=resources/chart-base-dark.png)

- Y-axis represents distance in meters on the left which can be configured using distance range (3) and represents Likeliness on the right (10) from 0 to 100%.
- **Set Sample Rate** (4) sets display refresh from 1 to 10 Hz, it does not change measurement sampling rate.
- **Time Window Settings** (5) can configure 5 to 60 seconds of timeline history on X-axis.
- Click legend entries (8) to hide or show series. Fullscreen (6) expands the chart and **Remove** (7) clears its cell without stopping measurements or disconnecting.
- Info Box (9) shows live values, dedicated Info Box Charts can also be created to show these values with large font. It displays `N/A` for unavailable values.

In **Stationary** mode:

1. Each point in the boxplot corresponds to a distance output from the RTL library.
2. A valid distance estimate is generated for every `N` CS procedures and the progress bar shows a percentage.
3. Hover over the interquartile range (the box) to view statistical results.
4. Click the table icon to open the table wizard showing timestamps and corresponding distance estimates.

   ![image](resources/sld452-image23.png?darkModeUrl=resources/sld452-image23.png)

### Data Analysis and Debugging

- Diagnostic data and raw IQ data can be captured in `.jsonl` format. An incidents button appears for warnings or errors, open it to inspect messages. Stop recordings and logging before closing the CSA.
- To record the distance estimates and related parameters, click the record icon in **Discovered Reflectors** menu, choose where to save the `.jsonl` file, and click stop when finished. Recording also includes ReflectorID to segregate data for each reflector.
- To record the BGAPI messages, click the **Log** button on top right corner, choose a `.jsonl` destination, run the test scenario, and click again to stop. Its color changes while active.

### Stopping Measurements and Troubleshooting

Disconnect a reflector to stop its measurement and wait for the disconnected state. Disconnecting the initiator stops the session and clears current reflector recording state.
- **Connection failure:** Check power, serial-port availability, and serial permission where applicable.
- **Firmware mismatch:** Flash firmware intended for this CSA version and reconnect.
- **No reflectors:** Check advertising, compatible firmware, and range, make sure the Scanning policy of Initiator matches the advertising policy of reflector. Reconnect the initiator to restart scanning.
- **Connection disabled:** Check the initiator connection and maximum reflector count.
- **Invalid settings:** Correct the combinations identified by the dialog error banner. For the cases where multiple reflectors are expected to perform ranging with the Initiator, higher procedure interval may be required to make sure that the initiator has enough time to compute the distance estimates.
