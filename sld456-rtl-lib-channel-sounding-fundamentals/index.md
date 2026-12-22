# Bluetooth LE Channel Sounding Fundamentals

## Introduction

The determination of distance between two devices can be approached through a variety of methods, including the utilization of electromagnetic waves, ultrasonic waves, laser, infrared waves, and radio waves.

For radio wave-based distance estimation, several approaches exist. Among them, the commonly used approaches include:

- *Received Signal Strength Indicator (RSSI)* based
- *Time* based
- *Phase* based

Existing Bluetooth LE (BLE) solutions such as real-time tracking, access control, and proximity based services heavily rely on distance estimation using an RSSI approach and/or Angle of Arrival (AoA) and Angle of Departure (AoD) technologies.

## Channel Sounding

Channel Sounding (CS) is a new feature introduced by the Bluetooth SIG for distance estimation between two Bluetooth LE devices. The standard employs both phase and time based approaches which are widely adopted in other wireless technologies. Using these approaches, and the optional multiple antenna support, the expected accuracy can be significantly higher than RSSI based measurements.

The standard defines 79 RF channels with 1 MHz separation for CS. Out of these, up to 72 channels are used for the actual transmission of CS tones and packets, while the rest are excluded due to overlap with primary advertising channels.

In CS, two peer devices, known as Initiator and Reflector, exchange information that is measured to produce a distance estimate between them. In CS, the Initiator transmits first, followed by the Reflector's response. A device supporting Bluetooth LE CS supports both the phase based and round-trip time measurement approaches explained below.

## Distance Estimation Based on Phase-Based Ranging (PBR)

The **Phase-Based Ranging (PBR)** approach works based on the principle that the phase shift introduced by a pure line of sight radio channel on a signal is a linear function of the distance $d$ between the transceivers and the frequency $f$ of the wave.

![phase-based ranging diagram](resources/phase-based-ranging.png?darkModeUrl=resources/phase-based-ranging.png)

For a radio wave with period $T = 1/f$, it's angular speed $w$ is:

$$
\begin{equation}
w =  {\phi \over t} = {2\pi \over T } \tag{1}
\end{equation}
$$

Where $t$ represents the time for propagation. Hence, the phase shift $\phi$ can be expressed in time and frequency as:

$$
\begin{equation}
\phi (f,t) =  2\pi ft \tag{2}
\end{equation}
$$

Replacing $t$ with $d/c$ in eq. 2, where $c$ is the speed of light and $d$ the distance between the devices, the phase shift with respect to distance is:

$$
\begin{equation}
\phi(f,d)  =  {2\pi f d\over c} \tag{3}
\end{equation}
$$

For a round trip distance $2d \le \lambda$, where $\lambda$ is the signal wavelength, the round trip phase shift can be expressed as:

$$
\begin{equation}
\phi  (f,d) = 2\pi f({2 d\over c}) = { 4\pi fd \over c} \tag{4}
\end{equation}
$$

Phase measurement is circular, meaning that it wraps around 2$\pi$ or after the wave propagates a total distance equal to the wavelength $\lambda$. For distance $d > \lambda /2$, the wrapped phase shift of the round trip can be expressed as:

$$
\begin{equation}
\phi (f,d) = {4\pi fd\over c}\space  mod \space 2\pi \tag{5}
\end{equation}
$$

Rearranging eq. 5, distance is:

$$
\begin{equation}
d(f, \phi) = {c \phi \over 4\pi f} mod {c\over 2f}  \tag{6}
\end{equation}
$$

Due to phase wrapping, round trip distance measurements are only unambiguous within half-wavelength distance. In practice, though, we want to measure longer distances than that.

![phase wrap ambiguity](resources/phase-wrap-ambiguity.png?darkModeUrl=resources/phase-wrap-ambiguity.png)

To unwrap the phase and estimate distance without ambiguity, the phase shift can be measured at two or more distinct tones [1].

$$
\begin{equation}
d(f1, \phi_1) = {c \phi_1 \over 4\pi f_1} mod {c\over 2f_1}  \tag{7}
\end{equation}
$$

$$
\begin{equation}
d(f2, \phi_2) = {c \phi_2 \over 4\pi f_2} mod {c\over 2f_2} \tag{8}
\end{equation}
$$

Combining eq. 7 and 8, the spatial distance measured using the two tones can be represented as:

$$
\begin{equation}
d(\Delta \phi, \Delta f) = {c \Delta \phi  \over 4\pi \Delta f} mod {c\over 2\Delta f} \tag{9}
\end{equation}
$$

From eq. 9, the distance wrap or the maximum distance that can be measured using multiple tones PBR, can be determined as follows, where $\Delta f =1$ MHz is the minimum separation between two tones:

$$
\begin{equation}
d_{max} = {c\over{2\Delta f}} = 150 m \tag{10}
\end{equation}
$$

With a $2$ MHz separation, for instance, if only odd or even channels are used to optimize and save time, the maximum distance that can be measured without ambiguity is reduced by half, resulting in $d_{max}=75$ m.  

### Eliminating Local Oscillator Phase Offset

Note that the Reflector device does not have to lock the Local Oscillator (LO) to the incoming signal and transmit back to the Initiator. By keeping the LOs on between TX/RX, exchanging tones and doing two-way phase difference measurements, the unknown initial phases of the LOs can be canceled out, and the spatial phase rotation can be measured.

![local oscillator phase offset](resources/cs-3.png?darkModeUrl=resources/cs-3.png)

Let **Phase Correction Term (PCT)** be defined by the angle, if added to the internal angle of the LO, would result in a phase identical to that of the incoming signal. Then, the measured phase at the Reflector is:

$$
\begin{equation}
PCT_R = \theta_I + \theta_p - \theta_R \tag{11}
\end{equation}
$$

Similarly, the measured phase at the Initiator side is:

$$
\begin{equation}
PCT_I = \theta_R + \theta_p - \theta_I \tag{12}
\end{equation}
$$

The round trip phase rotation is then:

$$
\begin{equation}
PCT_R + PCT_I = (\theta_I + \theta_p - \theta_R) + (\theta_R + \theta_p - \theta_I) = 2\theta_p \tag{13}
\end{equation}
$$

## Distance Estimation Based on Round-Trip Time (RTT)

The **Round-Trip Time (RTT)** approach allows distance estimation by measuring the round trip propagation delay. Given the same time base on both devices, sufficient precision of Time of Departure (ToD) and Time of Arrival (ToA) for the required distance accuracy, and under ideal line of sight conditions, then the distance $d$ can be calculated as shown in the equation below, where $c$ is the speed of light.

![round trip time](resources/round-trip-time.png?darkModeUrl=resources/round-trip-time.png)

$$
\begin{equation}
d = c\times {RTT\over 2}  \tag{14}
\end{equation}
$$

$$
\begin{equation}
d = c\times{(ToA_R - ToD_I) + (ToA_I - ToD_R) \over 2 }  \tag{15}
\end{equation}
$$

Where:

- $RTT$ is the round-trip time
- $c$ is speed of light
- $ToA_R$ is Time of Arrival at the Reflector
- $ToD_I$ is Time of Departure at the Initiator
- $ToA_I$ is Time of Arrival at the Initiator
- $ToD_R$ is Time of Departure at the Reflector

## Bluetooth Channel Sounding Procedure

Bluetooth CS procedure consists of a series of radio operations in which the Initiator and Reflector devices exchange information that is used to either calibrate each other or measure distance between them.

For a CS procedure to start, the peer devices must first form an encrypted connection. Once an encrypted connection is in place, the CS is configured and security information is exchanged, after which the CS procedure can begin.

A CS procedure can be divided into one or more CS events. A CS procedure (and hence the first CS event in a CS procedure) is started  *CS offset* from the timing of Asynchronous Connection-oriented Logical (ACL) connection event anchor point. A CS event may contain one or more subevents. A CS subevent on its turn may contain two or more CS steps. The figure below shows the relationship between CS procedures, CS events, CS subevents, and CS steps.

![CS procedure](resources/cs-0.png?darkModeUrl=resources/cs-0.png)

It is important to note that the BLE connection roles of the devices are not strictly tied to CS roles, which allows both central and peripheral devices to assume either the Initiator or Reflector role. In the above figure, it is assumed that the central device is the Initiator and the peripheral device is the Reflector.

In a CS step, bilateral exchange between the peer devices occurs. In each step, the Initiator transmits first and the Reflector responds with one or more transmissions. These transmissions may be GFSK modulated packets, or ASK modulated tones, or both. After receiving the packets, tones, or both from the other peer device, the devices do time and/or phase measurements on their own. One of the devices sends back its measured data over a Bluetooth connection using the Ranging Service (RAS) GATT to the peer device, which then determines the actual distance estimate. Note, however, that the determination of distance measurements is outside the scope of the Bluetooth Channel Sounding specification.

CS steps require a precise timing synchronization between the Initiator and Reflector devices. Between the CS steps there is a time separation defined as *T_FCS* to allow frequency hopping. Refer to the core specification for the permitted values of *T_FCS*.

![A frequency hop period (T_FCS) separates each CS step from the next](resources/T-FCS.png?darkModeUrl=resources/T-FCS.png)

The spec defines four CS step mode types, each designated for a specific purpose as detailed below.

### Mode-0 Steps

CS step mode-0 CS is used to measure and calibrate the frequency offset between the Initiator and Reflector at a given frequency.

Each subevent in a CS procedure begins with one to three mode-0 steps to provide calibration information for the remaining CS steps within that subevent. Based on the mode-0 step results, the Fractional Frequency Offset (FFO) is calculated which will be used by the Initiator device to align the timing of CS steps and transmit frequencies during non-mode 0 CS steps.

The structure of CS step mode-0 is depicted as follow.

![structure of CS step mode 0](resources/mode-0-step.png?darkModeUrl=resources/mode-0-step.png)

\* **CS_SYNC_0_I** is a CS SYNC packet sent from the Initiator to the Reflector during mode-0 steps.

\*\* **CS_SYNC_0_R** is extended packet—CS SYNC followed by CS Tone sent by the Reflector to the Initiator during mode-0 steps.

For additional information on CS SYNC and CS extended packet formats, refer to [Channel Sounding Packet Formats](#channel-sounding-packet-format).

*T_SY* is the duration of the CS SYNC packet which depends on the PHY used.

*T_RD* is ramp-down time in which the transmitter is allowed to remove the transmitted energy from the RF channel. It's value is $5 \space us$.

*T_IP1* is the idle time between the end of transmission from the Initiator and the start of the transmission from the Reflector. Please refer to the core specification for the permitted values of *T_IP1*.

*T_FM* is the duration of the frequency measurement; and it's value is $80 \space us$ for step mode-0.

### Mode-1 Steps

Mode-1 step is used to measure the round-trip time between the intiator and the Reflector. The structure of step mode-1 is depicted below.

![CS mode 1 steps](resources/mode-1-step.png?darkModeUrl=resources/mode-1-step.png)

\* **CS_SYNC_1** is a CS SYNC packet exchanged between the Initiator and Reflector during step mode-1.  For additional information on CS SYNC packet format, refer to [Channel Sounding Packet Formats](#channel-sounding-packet-format).

The duration of *T_SY* in step mode-1 depends on the PHY used and the use of the optional Sounding Sequence or Random Sequence bits described in [Channel Sounding Packet Formats](#channel-sounding-packet-format).

### Mode-2 Steps

Mode-2 step is used to measure the phase rotation of the RF signal between the Initiator and the Reflector. The structure of mode-2 step is depicted as follow.

![CS mode 2 steps](resources/mode-2-step.png?darkModeUrl=resources/mode-2-step.png)

\* **CS tone** is Amplitude Shift Keying (ASK) modulated continuous carrier wave.

*T_SW* is antenna switching duration.

*T_PM* is the phase measurement period. Please refer to the core specification for the permitted values of *T_PM*.

*T_IP2* is the idle time between the end of transmission from the Initiator and the transmission from the Reflector. Refer to the core specification for the permitted values of *T_IP2*.

*N_AP* is the number of antenna paths.

### Mode-3 Steps

Mode-3 step is used to measure the phase rotation of the RF signal and the round-trip time between the Initiator and the Reflector. The structure of mode-3 step is depicted as follow.

![CS mode 3 steps](resources/mode-3-step.png?darkModeUrl=resources/mode-3-step.png)

\* **CS_SYNC_3_I** is extended packet—CS SYNC followed by CS Tone sent by the Initiator to the Reflector.

\*\* **CS_SYNC_3_R** is extended packet—CS Tone followed by CS SYNC sent by the Reflector to the Initiator. For additional information on the extended packet format, see the next section, *Channel Sounding Packet Formats*.

Note that the specification requires the implementation of mode-0, mode-1, and mode-2 steps as mandatory. Mode-3, however, is optional.

## Antenna Switching in Channel Sounding

The Bluetooth core specification 6.0 introduces the use of multiple antennas for channel sounding as an optional feature to improve distance measurement accuracy. By switching between antennas during phase measurements, we leverage antenna polarization diversity, thereby increasing the likelihood of measuring the signal with good Signal-to-Noise Ratio (SNR). This reduces the likelihood of errors and increases the reliability of distance estimation. Such antenna diversity is especially important for applications that require high accuracy in challenging radio environments, including non-line-of-sight (NLOS) reception and multipath propagation.  

The specification allows each initiator and reflector device to switch between up to 4 antenna paths within a step that involves CS tone exchange. An antenna path is the combination of a given antenna selected by the initiator and a given antenna selected by the reflector. Thus, the total number of antenna paths (i.e. N_AP) range between 1 and 4. As a result, CS supports 8 possible combinations of antenna configurations, known as antenna configuration index (ACI) as illustrated below.

![Antenna Switching](resources/antenna-switching.png?darkModeUrl=resources/antenna-switching.png)

## Channel Sounding Packet Format

In general, there are three packet formats defined in channel sounding:

- CS SYNC
- Extended packet—CS SYNC followed by CS Tone
- Extended packet—CS Tone followed by CS SYNC

### CS SYNC Packet

CS SYNC is a specific modulated bit sequence defined for CS. The packet format of CS SYNC is similar to that of LE Uncoded PHY, except that CS SYNC packet has **no PDU, CRC or CTE fields**. The contents of CS SYNC packet format are shown in the following figure.

![CS SYNC package format](resources/cs-sync.png?darkModeUrl=resources/cs-sync.png)

The duration of a CS SYNC packet with no Sounding Sequence or Random Sequence fields is $44 \space us$ when using 1M PHY, and $26 \space us$ when using 2M PHY.

The mode-0 CS SYNC packets are sent without the optional Random Sequence or Sounding Sequence.

#### Preamble

The same rules defined for the preamble of the LE uncoded PHY packet format applies to the preamble of CS SYNC packet. The length of the preamble is 1 octet when using 1M PHY, and 2 octets when using 2M  PHY.
  
#### CS Access Address

CS Access Addresses are used for synchronization, security, and round-trip time purposes. Each CS Access Address is a sequence of bits that is cryptographically generated using a dedicated CS Deterministic Random Bit Generator (DRBG).

#### Trailer

The CS trailer is a sequence of 4 bits alternating between 0 and 1 bits. The trailer sequence is **1010** when the most significant bit of the Access Address is 0; otherwise, it is **0101**.

#### Sounding Sequence

Sounding Sequence is an optional feature that can be either 32 or 96 bits long. If present, one or more 4-bits long marker signals are added to the sounding sequence for resilience against spoofing attacks.

#### Random Sequence

Random Sequence is also an optional feature that can be 32, 64, 96, or 128 bits long.

### Extended Packet—CS SYNC followed by CS Tone

This packet format has two mode-specific variations:

- CS_SYNC_0_R: transmitted by the Reflector in CS step mode-0.
- CS_SYNC_3_I: transmitted by the Initiator in CS step mode-3.

![Extended packet format—CS SYNC followed by CS Tone](resources/cs-sync-followed-by-tone.png?darkModeUrl=resources/cs-sync-followed-by-tone.png)

### Extended Packet—CS Tone followed by CS SYNC

The occurrence of this packet format is during CS_SYNC_3_R, i.e packet transmission from Reflector to Initiator in mode-3.

![Extended packet format—CS Tone followed by CS SYNC](resources/cs-tone-followed-by-sync.png?darkModeUrl=resources/cs-tone-followed-by-sync.png)

In both extended packet formats, the CS tone and CS SYNC are transmitted on thcs e same RF frequency.

In both extended packet formats, the duration of the guard time *T_GD* is $10 \space us$. However, the duration of the full extended packet formats is variable and depends on several factors. Please refer to the core specification for more details.

## Channel Sounding Security

CS has included various security features to detect and reduce the probability of distance spoofing. The table below summarizes the different types of vulnerabilities associated with proximity-based services and the corresponding mitigation approaches that CS provides.

|  Vulnerability  |  Description  |
|------------|------------|
| **Impersonation attack**: an attacker attempts to break the authentication by impersonating the legitimate transceivers. | :para[This kind of attacks can be prevented using good cryptography and a state-of-the-art authentication/signature protocols.] :para[In CS, data exchange between Initiator and Reflector devices occurs on an encrypted connection.] :para[CS uses DRBG to randomize CS Access Address, channel list order, sounding sequence marker and marker position in CS SYNC packets, tone extension slot present information, etc.] :para[A CS device returns CS Access Address quality indication value for CS_SYNC packet received in a CS step. This information can be used for security measures.] |
| **Range extender attacks**: an attacker amplifies the signal without altering the phase or frequency, making the devices appear closer to each other than they actually are. | :para[PBR based measurement cannot prevent this kind of attack since an attacker can amplify or relay the signal beyond the ambiguity range. However, ToF measurement (i.e RTT approach) can prevent such attacks since time does not roll over.] :para[CS allows for the use of RTT and PBR ranging in the same subevent, or in the same step (i.e mode-3) to obtain two partially independent distance estimates. The discrepancy between the RTT and PBR measurement results can be used by the application for security measures.] |
| **Phase manipulation attack**: an adversary manipulates the phase of the constant tone signal to reduce the estimated distance. | This kind of attack only affects phase and not the time. Thus, RTT can be used with PBR to provide additional security layer to detect this kind of attacks.  |
| **Early Detect Late Commit (EDLC)**: an attacker aims at decreasing the ToF, for instance, by detecting a bit in a symbol and predicting the symbol even before receiving it completely. | :para[This kind of attack affects GFSK modulated packets, i.e mode-0, mode-1 and mode-3. As such, PBR can offer protection against such attacks within the ambiguity range.] :para[CS step mode-1 and mode-3 allow sending CS SYNC packets with an optional Sounding sequences or Random Sequence, which can provide capabilities to potentially detect whether an attacker is present. Using Random sequences, it is possible to measure how much a received GFSK modulated packet signal differs from the expected packet signal. Using Sounding sequence, it is possible to detect the position of one or more marker signals.] :para[In Addition, CS introduces **Normalized Attack Detector Metric (NADM)**, which provides a measure of how much a received GFSK modulated packet signal differs from the expected packet. Please refer to the core specification to learn more about NADM values and their corresponding indications for the likelihood of attacks.] |

## Channel Sounding Ranging Profile

The **Ranging Profile (RAP)** specification enables distance-measurement applications to read
ranging results from a remote device and configure the desired content and delivery over GATT
using the **Ranging Service (RAS)**.

RAP defines two primary device roles:

* **Ranging Responder (RRSP)**:
    * **Function**: Provides ranging results to a remote device by implementing RAS.
    * **Role**: Acts as a GATT Server.

* **Ranging Requester (RREQ)**:
    * **Function**: Requests ranging results from an RRSP and processes these results to produce distance estimations.
    * **Role**: Acts as a GATT Client.

For more details on RAP and RAS, please refer to the standard profile and service specifications [4], [5].


## References

[1] Zand, Pouria, et al. "A high-accuracy phase-based ranging solution with Bluetooth Low Energy (BLE)." 2019 IEEE wireless communications and networking conference (WCNC). IEEE, 2019.

[2]. Bluetooth Core 6.0 Specification: https://www.bluetooth.com/specifications/specs/core-specification-6-0/.

[3]. White paper: Distance Bounding Protocol for Bluetooth Secure Access: https://www.imec-int.com/en/expertise/sensors-for-iot/secure-system-solutions/distance-bounding-white-paper.

[4]. Bluetooth Ranging Profile 1.0 Specification: https://www.bluetooth.com/specifications/specs/ranging-profile-1-0/.

[5]. Bluetooth Ranging Service 1.0 Specification: https://www.bluetooth.com/specifications/specs/ranging-service-1-0/.
