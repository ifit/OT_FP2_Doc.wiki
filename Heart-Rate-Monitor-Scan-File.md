<!-- TITLE: Heart Rate Monitor Scan File -->
<!-- SUBTITLE: Contains data of nearby Wireless Heart Rate Monitors -->

# Overview

The Heart Rate Monitor Scan File shall contain a list of scanned heart rate monitors.

## Format

| File Header | Number of Monitors | Monitor 1 | Monitor 2 | ... | Monitor n |
|:-----------:|:-----------------:|:---------------:|:---------------:|:---:|:---------------:|
| 44 bytes    | 1 byte            | 16 bytes        | 16 bytes        | ... | 16 bytes        |

### File Header

The Index File starts with the standard
[Icon File Header Format](../general-formats#file-header)

### Number of Monitors

The number of scan results that this file contains. Valid range is 0-255.

### Monitor Entry

The entries are:

| Entry Type | Payload  |
|:----------:|:--------:|
| 1 byte     | 15 bytes |

| Type Value | Payload Description                 |
|:----------:|:-----------------------------------:|
| 0          | ANT+ Monitor                      |

#### ANT+ Heart Rate Monitor Entry

All of the following values are interpreted as integers unless otherwise noted. The entries in this field are filled by third party devices and are expected to follow the [ANT+ Heart Rate Monitor Profile](https://www.thisisant.com/resources/heart-rate-monitor/).

| Type   | ANT+ Device Number | Signal Strength | ANT+ Manufacturer ID | Serial Number LSB | Serial Number MSB | Hardware version | Software version | Model Number | Calculated Serial Number |
|:------:|:---------------:|:----------------:|:----------------------:|-------------------:|---------------------:|-----------:|------------:|----------------:|----------------:|
| 1 byte = 0 | 4 bytes            | 1 byte              | 1 byte           | 1 byte              | 1 byte           |1 byte              | 1 byte           | 1 byte           | 4 bytes |

