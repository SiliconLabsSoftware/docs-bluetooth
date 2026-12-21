# Channel Sounding Capabilities & Configurability

Channel Sounding performance depends on a coordinated set of radio, scheduling, and algorithm parameters. This page explains how to configure the SoC and NCP in Channel Sounding applications.

- High-level capability matrix with build-time macro references
- Focused CS procedure parameter table (intervals, repetitions, steps)
- Detailed sections on scheduling strategy, antenna configuration (tone, sync, offset), algorithm mode behavior, channel map presets & custom constraints
- Guidance for multi-connection CS scheduling

## Configuration Methods

### Build Time

At build time, the default initiator and reflector configurations are set via the header files (`cs_initiator_config.h`, `cs_reflector_config.h`) or in the Component Editor (SoC only) as shown below.

![CS Initiator Component](resources/cs-initiator-comp.png?darkModeUrl=resources/cs-initiator-comp.png)

![CS Reflector Component](resources/cs-reflector-comp.png?darkModeUrl=resources/cs-reflector-comp.png)

The following table provides the locations of the header files for SoC and host-NCP applications.

:::custom-table{width=10%,20%,20%,50%}
| Mode | Initiator header | Reflector header | Notes |
|---------|------------------|------------------|-------|
| SoC | `config/cs_initiator_config.h` | `config/cs_reflector_config.h` | Header or Component Editor (regenerates config/*.h) |
| NCP| `bt_cs_host/config/cs_initiator_config.h` | `bt_cs_host/config/cs_reflector_config.h` | The header files referenced are from the host application project; NCP-side component changes are ignored unless manually mirrored.|
:::

### Runtime

The host and SoC applications initialize the initiator and reflector roles with the default config structs. They can be overwritten by modifying the fields of the `cs_initiator_config_t` and `cs_reflector_config_t` structures.

The general recommendation is to use runtime overrides to experiment and push stable values back into macros for production.

## CS Capabilities

The software corresponding to this document version supports up to 4 reflector connections with an initiator. See [Multi-Connection CS](#multi-connection-cs) for more details.

The following table lists the Channel Sounding features and indicates whether each option is supported, configurable, or fixed in the stack. For configurable options, the corresponding macro is provided.

| Feature | Supported | Not Supported | Config |
|:----------------|:----------|:---------------------------|:------------------------------|
| Main Mode | Mode 1 (RTT), Mode 2 (PBR) | Mode 3 (PBR + RTT) | `CS_INITIATOR_DEFAULT_CS_MAIN_MODE`|
| Submode | Mode 1 | Mode 2, Mode 3 | `CS_INITIATOR_DEFAULT_CS_SUB_MODE` (see [Known Issues and Limitations](./09-known-issues-and-limitations.md))|
| Channel Selection Type | Algorithm #3b | Algorithm #3c | Fixed¹ |
| RTT Payload Type | RTT Fractional 96‑bit sounding sequence | All other RTT payload variants | Fixed¹ |
| CS Sync PHY | 1M | 2M, 2M 2BT | Fixed¹ |
| Connection PHY | 1M, 2M | - | `CS_INITIATOR_DEFAULT_CONN_PHY` |
| Procedure Repeat Mode | 0 (free-running), 1 (single-shot) | >1 | `CS_INITIATOR_DEFAULT_MAX_PROCEDURE_COUNT` (see [CS Maximum Procedure Count](#cs-maximum-procedure-count))|
| Subevent Length | 1.25 ms - 3.999 s | - | `CS_INITIATOR_DEFAULT_MIN_SUBEVENT_LEN` and `CS_INITIATOR_DEFAULT_MAX_SUBEVENT_LEN`
| Mode 0 Step Count | 1–3 | - | `CS_INITIATOR_DEFAULT_MODE0_STEPS` |
| Quality Indicators | None | Tone Quality Indicator, Attack Detection Metric, TX SNR control | - |

¹ Single supported value

## RTL Algorithm Modes

Three algorithm modes are supported to fit different use cases:

1. `SL_RTL_CS_ALGO_MODE_TRACKING_ACCURACY_OPTIMIZED`: use this mode to track moving targets
2. `SL_RTL_CS_ALGO_MODE_TRACKING_LATENCY_OPTIMIZED`: use this mode to track fast-moving targets requiring low latency
3. `SL_RTL_CS_ALGO_MODE_STATIONARY`: use this mode to estimate the distance of stationary objects.

Similar to the CS configuration, the RTL algorithm mode is configured in the `config/cs_initiator_config.h` file defined by `CS_INITIATOR_DEFAULT_ALGO_MODE` macro.

In the SoC initiator application, by default, the initiator uses the TRACKING_LATENCY_OPTIMIZED mode. STATIONARY mode can be selected by pressing Button 1 on the WSTK at startup. Press **BTN1** on the WSTK while resetting the device to select STATIONARY mode.

Important notes:

- In STATIONARY mode, a valid distance estimation is produced for every 100 CS procedures. Hence, extra care must be taken to the returned [error code](https://docs.silabs.com/rtl-lib/latest/rtl-lib-api/sl-rtl-error) by the algorithm.  
  - SL_RTL_ERROR_ESTIMATION_IN_PROGRESS is returned by `sl_rtl_cs_process` and `sl_rtl_cs_get_distance_estimate` methods when the distance estimate is not ready.
  - SL_RTL_ERROR_SUCCESS is returned by `sl_rtl_cs_process` and `sl_rtl_cs_get_distance_estimate` methods when the distance estimate is ready.
- In STATIONARY mode, the algorithm estimates distances with a resolution of 0.1 m.
- There is currently no observable difference in the results between STATIONARY and TRACKING modes in RTT.

## CS Procedure Parameters

The following table highlights the CS procedure parameters typically modified on the initiator to trade off update rate, power consumption, and measurement robustness for the selected RTL algorithm. It also provides the macro(s) that configure the parameter.

| CS Procedure Parameter | Supported Values | Config |
|:-----------------------|:---------------------------|:---------------------------------|
| Procedure Interval | 1-255 | `CS_INITIATOR_DEFAULT_MIN_PROCEDURE_INTERVAL`, `CS_INITIATOR_DEFAULT_MAX_PROCEDURE_INTERVAL` (see [CS Procedure Interval](#cs-procedure-interval) for details) |
| Procedure Scheduling | Frequency/Energy optimized, Custom | `CS_INITIATOR_DEFAULT_PROCEDURE_SCHEDULING` (see [CS Procedure Scheduling](#cs-procedure-scheduling)) |
| CS Tone Antenna | ACI indices (0,1,4,7) | `CS_INITIATOR_DEFAULT_CS_TONE_ANTENNA_CONFIG_IDX_REQ` (see [CS Tone](#cs-tone))|
| Channel Map Preset | HIGH(72), MED(37), Custom | `CS_INITIATOR_DEFAULT_CHANNEL_MAP_PRESET` (see [Channel Maps](#channel-maps)) |
| TX Power | 10 dBm | `CS_INITIATOR_DEFAULT_MAX_TX_POWER`, `CS_REFLECTOR_MAX_TX_POWER_DBM` (see [CS TX Power](#cs-tx-power) for details)|

In addition to the above configurations, logging, RAS profile, and other general settings for the initiator and reflector roles are configurable via the initiator and reflector components.

> **Note**: See [Supported CS Step Data Combinations](https://docs.silabs.com/rtl-lib/10.0.2/rtl-lib-api/sl-rtl-cs) for the supported combinations of measurement mode, RTL algorithm mode, and channel map.
>
> **Default Configuration**: Sample applications default to `TRACKING_LATENCY_OPTIMIZED` algorithm mode, `HIGH` channel map (72 channels), frequency-optimized procedure scheduling, and free-running repeat mode (0). Adjust these per application needs.

## Advanced Configuration Topics

### Channel Maps

The standard defines 79 RF channels with 1 MHz spacing in the 2.4 GHz band, with channel indices ranging from 0 to 78. The allowed range for channel sounding usage is a minimum of 15 channels and a maximum of 72 channels. Channels with indices `0`, `1`, `23`, `24`, `25`, `77` and `78` are excluded due to overlap with primary advertising channels.

![Channel Sounding RF Channels](resources/cs-rf-ch.png?darkModeUrl=resources/cs-rf-ch.png)

By default, the examples use all the allowed channels. You can use fewer channels to prioritize speed and energy efficiency over maximum accuracy. to prioritize speed and energy efficiency over the highest possible accuracy.

The following table summarizes the supported channel map preset values defined in the `cs_channel_map_preset_t` enum type.

:::custom-table{width=30%,10%,15%,45%}
|**Preset** | **Channel spacing**| **Number of channels** | **Channel map**                              |
|-----------|--------------------|------------------------|----------------------------------------------|
| `CS_CHANNEL_MAP_PRESET_HIGH`   | 1 | 72 |{0xFC, 0xFF, 0x7F, 0xFC, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x1F}  |
| `CS_CHANNEL_MAP_PRESET_MEDIUM` | 2 | 37 |{0x54, 0x55, 0x55, 0x54, 0x55, 0x55, 0x55, 0x55, 0x55, 0x15}  |
| `CS_CHANNEL_MAP_PRESET_CUSTOM`|  1 | :para[Minimum: 20] :para[Maximum: 72]    |                        |
:::

Each hex byte array represents a channel map, where each bit in a byte corresponds to one channel. A `1` indicates that the channel is enabled, while a `0` indicates it is disabled.  The bytes are arranged in big-endian order, while the bits within each byte are in little-endian order.

In general:

- A higher number of channels enhances the robustness of distance estimation by reducing large outliers.
- Larger channel spacing reduces the maximum possible range that can be measured due to aliasing effect. For more details, refer to [Channel Sounding Fundamentals](/bluetooth/{build-docspace-version}/rtl-lib-channel-sounding-fundamentals).

If `CS_CHANNEL_MAP_PRESET_CUSTOM` is chosen, the application will use `CS_CUSTOM_CHANNEL_MAP`, which is defined in `config/cs_initiator_config.h`.

By default, the custom preset enables all 72 channels. You can customize it by modifying the `CS_CUSTOM_CHANNEL_MAP` array. However, the custom channel map has certain limitations, and you must configure it with these limitations in mind:

- A custom channel map can be between channel `2` and channel `22`, and must contain minimum 20 channels with 1 MHz spacing, i.e. no channel can be skipped.
- A custom channel map can be between channel `26` and channel `76`, and must contain minimum 20 channels with 1 MHz spacing, i.e. no channel can be skipped.
- A custom channel map can be the same as `CS_CHANNEL_MAP_PRESET_HIGH`.
  
```c
// CS_CUSTOM_CHANNEL_MAP default
#define CS_CUSTOM_CHANNEL_MAP                        { 0xFC, 0xFF, 0x7F, 0xFC, 0xFF, 0xFF, 0xFF, 0xFF, 0xFF, 0x1F }
```

![Custom channel map configuration options](resources/cs-rf-ch-custom-ch-map.png?darkModeUrl=resources/cs-rf-ch-custom-ch-map.png)

The CS Initiator component uses the `sl_rtl_util_validate_bluetooth_cs_channel_map()` API to validate a custom channel map. If the requirements are not met, the application closes the connection and terminates with the error code 0x24: `CS_ERROR_EVENT_INITIATOR_FAILED_TO_GET_CHANNEL_MAP`.

Note that, for RTT, only the `CS_CHANNEL_MAP_PRESET_HIGH` is currently supported.

### Antenna Offset

For CS development boards (for example, BRD2606A), the distance offset caused by the antenna group delay is already calibrated and configured in the initiator and reflector sample applications.

For custom boards, the default values in the `SL_RAIL_UTIL_CS_ANTENNA_OFFSET_WIRELESS_CM` macro are set to 0. The antenna offset(s) must be determined for each antenna by following the wireless distance calibration procedure as described in Section 4 of [AN1493](https://www.silabs.com/documents/public/application-notes/an1493-antenna-design-guidelines-for-ble-channel-sounding.pdf). It can then be configured in `config/sl_rail_util_cs_antenna_offset_config.h` or via the **RAIL Utility, CS Antenna Offset** component under **Platform > Radio** in the Software Component Editor.

```c
// SL_RAIL_UTIL_CS_ANTENNA_OFFSET_WIRELESS_CM - antenna wireless offset array in centimeters (-32768..32767)
// If fewer than 4 antenna paths are available, 0 must be supplied for the non-existent elements.
// Example calibrated (board) values were: { 56, 67, 0, 0 }
#define SL_RAIL_UTIL_CS_ANTENNA_OFFSET_WIRELESS_CM        { 0, 0, 0, 0 }
```

### Antenna Configuration

#### CS Tone

The Antenna Configuration Index (ACI) during CS tone exchanges, as described in [Fundamentals](/bluetooth/{build-docspace-version}/rtl-lib-channel-sounding-fundamentals), is configured by the initiator. The supported ACI values depend on the number of antennas on the initiator and reflector devices.

For custom board designs based on EFR32xG24 SoC where ACI values 2, 3, 5, and 6 can be supported and there are two antenna select GPIO pins, they should be on the same port. This allows switching both GPIOs in a single LDMA instruction, and thus enables the lowest possible antenna switching time (t_sw) value.

The GPIO(s) for antenna switching are configured in the **RAIL Utility, AoX** component found under **Platform > Radio** in the Component Editor.

#### CS SYNC

For devices with multiple antennas, the antenna configuration can be modified to choose the antenna for CS SYNC packet reception. By default, the CS sync antenna configuration is set to CS_SYNC_SWITCHING where the device cycles through the available antennas in a repetitive order from 0x01 to 0x04. On the initiator, it can be changed in the `config/cs_initiator_config.h` file or in the CS Initiator component. On the reflector, it can be changed in the `config/cs_reflector_config.h` file or in the CS Reflector component.

### CS Procedure Scheduling

In free-running mode, the CS procedure schedule is determined by the connection interval and the procedure interval. There are two preset configurations for scheduling the CS procedures where the connection interval and CS procedure interval values are chosen to either optimize CS update frequency or energy consumption. By default, the CS procedures are scheduled to achieve the optimal CS update frequency for the configured algorithm mode and number of antenna paths.

The optimized CS procedure values of different initiator configurations for a single reflector connection are defined in `cs_initiator_client.c`. When CS submode is enabled, a calculated offset is added to the procedure interval based on the connection interval.

When custom procedure scheduling is used, the connection interval and procedure interval configured in `config/cs_initiator_config.h` are used to schedule the CS procedures. The values are ignored otherwise.

#### CS Procedure Interval

The procedure interval is defined as the number of connection events between consecutive measurement procedures. It is a crucial parameter as it determines the CS sample frequency (f_cs):

`f_cs = 1/(connection_interval * procedure_interval)`

Example: connection interval = 20 ms, procedure interval = 15 → f_cs = 1 / (0.020 s * 15) ≈ 3.33 Hz.

When reducing the procedure interval, keep in mind that the interval must also accommodate enough time for the initiator to complete distance calculations. Increasing the number of antenna paths, channels, or adding a sub-mode will result in more data, thereby requiring a longer procedure interval.

The CS procedure interval is configured to 38 by default for a minimum connection interval to achieve stable measurements in the following worst‑case single‑reflector configuration:

- PBR main mode with RTT submode
- `SL_RTL_CS_ALGO_MODE_TRACKING_ACCURACY_OPTIMIZED`
- `CS_ANTENNA_CONFIG_INDEX_DUAL_ONLY`
- `CS_CHANNEL_MAP_PRESET_HIGH`

#### CS Maximum Procedure Count

This defines the maximum number of CS procedures to be scheduled. If set to 0, the CS procedure
continues in free-running mode until explicitly stopped. If set to 1, the procedure will stop after running once, after which it is restarted by the application. Keep in mind that restarting the CS procedure consumes 9 connection intervals, and will therefore
result in slower sample frequencies.

Note that the max and min CS procedure intervals are ignored if the maximum procedure count is set to 1. In this case, the procedure interval is limited by the time it takes to restart the procedure. Restarting a procedure consumes 9 connection intervals. CS_REQ, CS_RSP, and CS_IND consume 2 intervals, after which the devices have 7 intervals to prepare for the procedure.

### CS Subevent Configuration

A CS subevent is one of the one-or-more scheduled subdivisions within a CS event. It contains a structured sequence of CS steps. Up to 32 subevents per CS procedure are currently supported. Shorter subevent lengths allow more subevents per procedure.

The application can configure the minimum and maximum subevent duration using the `min_subevent_len` and `max_subevent_len` parameters of the `sl_bt_cs_set_procedure_parameters()` API. In the Initiator example application, this can be configured using `CS_INITIATOR_DEFAULT_MIN_SUBEVENT_LEN` and `CS_INITIATOR_DEFAULT_MAX_SUBEVENT_LEN`. 

The actual values selected by the controller, such as `subevent_len`, `subevents_per_event`, `subevent_interval`, `event_interval` and `procedure_interval` are reported in the `sl_bt_evt_cs_procedure_enable_complete` event.

The number of subevents per event affects the required size of `CS_INITIATOR_MAX_RANGING_DATA_SIZE`. It should be calculated as:

```c
CS_INITIATOR_MAX_RANGING_DATA_SIZE = 4 + (subevents_per_event * 8) + (subevents_per_event * mode0_steps * mode0_size) + number_of_channels * ((1 + (antenna_paths + 1) * 4) + 1)
```

If RTT is included as a submode, add the following term to the equation:

```c
(1 + mode1_size) * number_of_channels / main_mode_steps
```

where `mode0_size` is 4 for the Reflector and 6 for the Initiator. `mode1_size` is 6, and `main_mode_steps` is 2. 

### Multi-Connection CS

The sample applications are optimized to achieve low latency in a 1:1 initiator-to-reflector setup where a single initiator is connected to a single reflector. To enable multiple simultaneous reflector connections with minimal procedure aborts, the CS procedure interval must be increased from its optimized single-connection interval value. The procedure interval can be increased by a multiple of the number of active connections.

Example scenario: Consider 3 reflector connections with a single initiator, medium channel map, TRACKING_ACCURACY_OPTIMIZED, 4 antenna paths, and PBR main mode as the initiator configuration. In this case, the frequency-optimized CS procedure interval is 13 (from `cs_initiator_client.c`) for a connection interval of 7 (8.75 ms).

For 3 CS connections, the `CS_INITIATOR_DEFAULT_MIN_PROCEDURE_INTERVAL` and `CS_INITIATOR_DEFAULT_MAX_PROCEDURE_INTERVAL` should be set to 3*13 = 39.

Alternatively, the connection interval can be adjusted to increase the procedure interval, which can help reduce power consumption on the reflector.

### CS TX Power

The reference board supports a maximum TX power of 10 dBm. This value can be changed in the `config/cs_initiator_config.h` file.

```c
// CS_INITIATOR_DEFAULT_MAX_TX_POWER (dBm) - Default: 10
#define CS_INITIATOR_DEFAULT_MAX_TX_POWER  10
```

## Channel Sounding Test APIs

The [Channel Sounding Test APIs](https://docs.silabs.com/bluetooth/latest/bluetooth-stack-api/sl-bt-cs-test) can be used for controlled radio measurements during hardware validation, Bluetooth qualification, or regional regulatory testing. These APIs enable CS-specific transmissions without establishing a Bluetooth LE connection.

Normal connected CS uses encryption and the CS security procedure. CS test mode uses a predefined test initialization for the deterministic random bit generator (DRBG) so that both devices can generate matching test sequences without negotiating CS security. A typical setup includes one EFR32 device under test (DUT) and a CS-capable RF tester.

### Usage

- Make sure that the **Channel Sounding test** (`bluetooth_feature_cs_test`) component is included in the NCP or SoC firmware running on the DUT.
- Read the CS capabilities supported by the EFR32 device using the [`sl_bt_cs_read_local_supported_capabilities()`](https://docs.silabs.com/bluetooth/latest/bluetooth-stack-api/sl-bt-cs#sl-bt-cs-read-local-supported-capabilities) command.
- Call [`sl_bt_cs_test_start()`](https://docs.silabs.com/bluetooth/latest/bluetooth-stack-api/sl-bt-cs-test#sl-bt-cs-test-start) with appropriate parameters (example below):
  - From the NCP Host or NCP Commander in NCP mode.
  - From the application logic in `app.c` in SoC mode.

  Key test parameters include:
  - `main_mode_type`: Use `sl_bt_cs_mode_rtt` for RTT mode to test CS_SYNC modulation and timing. Use `sl_bt_cs_mode_pbr` for PBR mode to test CS tone power, frequency, and phase.
  - `role`: Use `sl_bt_cs_role_initiator` or `sl_bt_cs_role_reflector`, depending on the test case.
- Check the command's return value and collect `sl_bt_evt_cs_result` and, when present, `sl_bt_evt_cs_result_continue` events, including completion and abort status. Refer to the [`sl_bt_evt_cs_result` data structure documentation](https://docs.silabs.com/bluetooth/latest/bluetooth-stack-api/sl-bt-evt-cs-result-s) for the fields to ignore when using the CS test APIs.
- Call [`sl_bt_cs_test_end()`](https://docs.silabs.com/bluetooth/latest/bluetooth-stack-api/sl-bt-cs-test#sl-bt-cs-test-end) to end the CS test. Wait for `sl_bt_evt_cs_test_end_completed` before restarting the test.

### Example

The following example shows how to call `sl_bt_cs_test_start()` with PBR as the main mode and the submode disabled:

```text
sl_bt_cs_test_start(2, 255, 0, 3, 0, 2, 1, 1, 60EA00, 0, 1, 127, 145, 145, 150, 40, 1, 0, 0, 255, 255, 0, 1, 1, 03020202)
```

The following table describes the parameters used in this example:

| Argument(s) | Meaning of first argument | Meaning of second argument |
|:------------|:--------------------------|:---------------------------|
| `2, 255` | Main mode: PBR (`2`) | Submode disabled (`255`) |
| `0, 3` | No main mode steps repeated | 3 calibration steps |
| `0, 2` | Role: initiator (`0`) | RTT type: fractional with a 96-bit sounding sequence (`2`) |
| `1, 1` | CS sync PHY: 1M | Antenna selection: 1 |
| `60EA00` | Subevent length, encoded as three bytes. Interpreted little-endian, this is `0x00EA60` = 60,000 µs | — |
| `0, 1` | Subevent interval `0` means a single subevent | Maximum subevents is 1 |
| `127` | Use maximum transmit power (`0x7F` is the API's maximum-power setting) | — |
| `145, 145` | `T_IP1`: 145 µs | `T_IP2`: 145 µs |
| `150, 40` | `T_FCS`: 150 µs | `T_PM`: 40 µs |
| `1` | `T_SW`: 1 µs | — |
| `0, 0` | Tone antenna configuration 0 | Reserved field |
| `255, 255` | No SNR control adjustment for initiator | No SNR control adjustment for reflector |
| `0, 1` | DRBG nonce 0 | Channel map repetition 1 |
| `1, 03020202` | Override configuration `1` | Four override bytes: `03020202`* |

**The override bytes can be changed based on the test requirements. In this example, `03020202` specifies 3 CS steps on channel 2 each time.*

For more information about Channel Sounding test modes and commands, refer to the latest Bluetooth Core Specification, [Vol. 4, Part E, HCI Commands and events](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core-62/out/en/host-controller-interface/host-controller-interface-functional-specification.html#UUID-c23ffd8c-8748-1728-54a8-673572bf7ca4), under *LE CS Test command* and [Vol. 6, Part F, Low Energy Test Scenarios](https://www.bluetooth.com/wp-content/uploads/Files/Specification/HTML/Core-62/out/en/low-energy-controller/rfphy-test-modes.html#UUID-cd6a494b-9701-0fe2-bc28-511a09565e6c), under *Channel Sounding test commands* and *Channel Sounding message sequence charts*. 
