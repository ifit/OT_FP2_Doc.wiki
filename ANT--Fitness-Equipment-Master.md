<!-- TITLE: ANT+ Fitness Equipment Master -->
<!-- SUBTITLE: This feature enables some ANT+ profiles through a SPI Relay. -->

# About
This feature implements SPI communication to the ANT+ SPI Relay.

### ANT+ SPI Relay
The ANT+ SPI Relay is a separate piece of hardware that has the following ANT+ channels/profiles implemented:
	1. Fitness Equipment (FE) Device Profile 
	2. Heart Rate Monitor (HRM) Profile
	3. Background Scan Channel

All profiles have been self verified to follow individual ANT+ device profile requirements (page transmission pattern, requestable pages etc). More documentation can be found at https://www.thisisant.com/developer/ant-plus/device-profiles/ The FE profile broadcasts at a message period corresponding to 4 Hz and profile specific pages 16, 17, 18, 19 and generic pages 70, 80, 81 have been implemented. The HRM profile is set up as a display and is able to decode profile specific pages 0 through 5 are implemented. In addition to the enabled device profiles, the relay has a background scanning channel in order to passively search for nearby ANT+ enabled devices.

### Communication between the SPI Relay and the Icon HAL hardware

The Communication between the HAL device and the Relay is done through the Serial Peripheral Interface (SPI). The details of this SPI communication are yet to be finalized and documented but their current implementation achieves the following.

1. Data for the FE data is sent from the HAL device to the SPI Relay. This includes things like speed, incline, time, calories etc. This data is maintained in the HAL device during a workout. One the Relay has this data, it loads it into the FE profile and broadcasts it.
2. The SPI Relay can pair to an ANT+ heart rate sensor. This pairing is currently done directly using the data sent to the FE profile; the heart rate source field is selected as ANT+ and a valid device number needs to provided. Once the relay has these two pieces of information it will try and pair with this HRM. Once paired, it will send back the detected heart rate to the HAL device. If the device disconnects, the heart rate sent back is the invalid value specified by the HRM profile. The HAL device can then decide whether to unpair from this heart rate monitor.
3. The Background Scan channel is currently configured to pick up devices that identify as heart rate monitors. It will try to pick up all the monitors that are within range and will record their signal strength and device number. Additionally it also picks up data in ANT+ HRM pages 2 and 3, which include the manufacturer ID and serial number. It will then transmit this data to the HAL device over SPI. The HAL device maintains this information in the Heart Rate Monitor Scan File.

The SPI communication is done at a rate of 4 Hz which was chosen to be as fast or faster than the ANT+ message period of the FE profile.
# Usage
This feature can be enabled in the HAL using the Kconfig tool. The SPI Relay has to be connected to one the SPI ports on the HAL device.
