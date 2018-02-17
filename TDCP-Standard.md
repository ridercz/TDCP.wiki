## Purpose

This document defines the *Teledildonics Control Protocol* (TDCP), a protocol for controlling sex toys from computer and over the computer networks such as Internet.

This document defines the base TDCP standard, the communications parties and messages that are being exchanged. It does not care about the communication channel used to send the messages.

## Parties

TDCP recognizes *Slave*, *Master* and *Gateway* devices.

### TDCP Slave

The slave device is the sex toy. It contains some interfaces (sensors and acutators).

* Sensors measure some kind of data and report the measured values to a master device. Typical examples of sensors may be a ambient temperature sensor, heart rate sensor, digital contact (open/closed), analogue contact, speed, bearing and geographic position etc.
* Acutators do something to the outside environment and device users and are controlled by the master device. Typical examples of acutators are vibration motors, TENS devices or generic digital or analogue contacts.

The slave devices SHOULD allow user to turn the individual interfaces on or off. If interface is turned off, the device should behave as it would not exist. 

For acutators, the slave devices MAY allow users to limit their maximal parameters, ie. maximal intensity of TENS stimulation. If the master device sets the acutator parameters outside the allowed range, the slave device MUST limit the parameters to tr specified limits.

### TDCP Master

The master device controls the sex toy. It might be controlled directly by the user of the slave device or by someone else, either locally or remotely.

The master device typically offers some kind of user interface to control the slave device. It can be specific to a given slave device or a generic one, capable to control any TDCP-compatible slave. The device map capability is provided for masters to get capabilities of slave devices and dynamically generate the user interface.

### TDCP Gateway

Gateways act as intermediaries and have characteristics of both masters and slaves. They can join multiple slaves together, add some own functionality and/or offer translation between different implementation of the protocol.

Typical example of TDCP Gateway might be software running on user's computer or mobile device. It might for example translate local [TDCP over serial](TDCP-over-serial) communication with cable- or Bluetooth controlled Slave to [ATDCP over IRC](ATDCP-over-IRC) and allow the slave to be controlled over the Internet. 

The gateway may add its own sensors or acutators. For example it may add bearing, speed and geographic position from its own sensors.

## Messages

Messages are either send from master to slave (they have prefix `TDM:`) or from slave to master (with the `TDS:` prefix). Messages are strings in the following general format:

    PREFIX:TYPE NAME1=value1,NAME2=value2...

* `PREFIX` is required and identifies the string as TDCS message and specifies if the message is from slave to master (`TDS`) or from master to slave (`TDM`).
* `TYPE` is required and denotes the message type (see below).
* `NAME=value` pairs are optional (may be required for specific message types) and contain arguments of the message.

The messages and their values are case sensitive and are generally in UPPERCASE. Values may contain any printable 7-bit ASCII characters, except CR, LF, TAB and COMMA.

### TDM:ID (Master Identification Request)

    TDM:ID

This message has no arguments. Upon receiving, slave MUST respond with `TDS:ID` message.

### TDS:ID (Slave Identification)

    TDS:ID TDCPV=1.0,NAME=device name,MODEL=device model,VENDOR=device vendor,VERSION=device version

* `TDCPV` is version of the TDCP standard. Current version is `1.0`.
* `NAME` is arbitrary string. The device SHOULD allow user to set custom name, if practical.
* `MODEL` and `VENDOR` are arbitrary strings defined by vendor.
* `VERSION` is numeric version number in the `major.minor.revision` format, ie. `1.0.0`.

**Example:**

    TDS:ID TDCPV=1.0,NAME=My Device,MODEL=TDCS Example Device,VENDOR=ACME Corporation Ltd.,VERSION=1.0.0

### TDM:MAP (Master Device Map Request)

    TDM:MAP

This message has no arguments. Upon receiving, slave MUST respond with `TDS:MAP` message.

### TDS:MAP (Slave Device Map Response)

    TDS:MAP INTERFACE_ID=interface name, INTERFACE_ID=interface name,...

This message contains list of all available interfaces. `INTERFACE_ID` is identifier, which denotes type of the interface and its sequential number (see Interfaces below). Value is human-readable interface name. 

The slave device MAY allow users to edit the human-readable interface names. If the user interface of master device is dynamically generated, the controls SHOULD be displayed in the sequence specified in message.

**Example:**

    TDS:MAP STMP00=Ambient temperature,SHRS00=Heart rate,AELS00=TENS Channel 1, AELS01=TENS Channel2,AVIB00=Vibrator

### TDM:SET (Master Acutator Set Request)

    TDM:SET INTERFACE_ID=value

Upon receiving, slave MUST set the acutator to given value and respond with `TDS:STATUS` message. For syntax of acceptable values see Interfaces below.

**Example:**

    TDM:SET AVIB00=ff

### TDM:STOP (Master Stop Request)

    TDM:STOP

Upon receiving this message the slave MUST turn off all acutators and respond with `TDS:STATUS` message.

### TDM:STATUS (Master Status Information Request)

    TDM:STATUS

Upon receiving, slave MUST respond with `TDS:STATUS` message.

### TDS:STATUS (Slave Status Information Response)

    TDS:STATUS INTERFACE_ID=value,INTERFACE_ID=value,...

This message contains list of all available interfaces and their current values. For syntax of acceptable values see Interfaces below.

**Example:**

    TDS:STATUS STMP00=20,SHRS00=60,AELS00=00000000,AELS01=00000000,AVIB00=FF

### TDS:ERROR (Slave Error Response)

    TDS:ERROR CODE=value,MESSAGE=error message

Slave responds with this message when it receives invalid command from master. The `CODE` is numeric error code, `MESSAGE` is human readable error message.

Error codes:
* `00` - Unknown or internal error.
* `01` - Invalid syntax, text cannot be parsed as TDCP message.
* `02` - Invalid prefix, message does not start with `TDM:` prefix.
* `03` - Invalid type, message type is unrecognized or unsupported.
* `04` - Invalid or missing parameter(s).
* `05` - `9F` - Reserved.
* `A0` - `EF` - Vendor specific.
* `F0` - `FF` - Reserved.

**Example:**

    TDM:SET AVIB99=FF
    TDS:ERROR CODE=04,MESSAGE=Interface AVIB99 not found

## Interfaces

Interfaces are either acutators or sensors. They are marked  with identifiers consisting of four letters and two hedadecimal numbers, such as `AELS00`.

* The *first letter* denotes if the interface is acutator (`A`) or sensor (`S`).
* The *next three letters* define the interface type.
* The *two hexadecimal numbers* from `00` to `FF` are the sequential number within given device.

### Sensors

#### STMP (Temperature Sensor)

Measures temperature in degrees celsius. Value is integer (with optional sign).

#### SHRS (Heart Rate Sensor)

Measures heart rate. The value is single byte denoted as hexadecimal number, which contains number of beats per minute (bpm). So `SHRS00=4B` means 75 bpm.

#### SGPS (GPS Sensor)

Measures geographic position. Value is space delimited decimal degrees of latitude and longitude with optional sign and dot as decimal separator, ie. `SGPS0=50.1168078 14.4074472` means 50°7'0.508"N, 14°24'26.810"E.

#### SSPD (Speed Sensor)

Measures current speed in meters per second. Value is decimal number with dot as decimal separators. 

#### SBEA (Bearing Sensor)

Measures current bearing (direction) in integer degrees.

#### SALT (Altitude Sensor)

Measures current altitude above sea level in integer meters with optional sign.

#### SGDI (Generic Digital Input Sensor)

Represents any generic open/closed sensor. The value is  `0` (means open circuit) or `1` (means closed circuit).

#### SXnn (Vendor-Specific Sensor)

Vendor may define custom sensors as long as their identifier starts with the letter `X`. Format and meaning of value is left to vendor.

### Acutators

#### AVIB (Vibration Acutator)

Represents vibration motor. Value is hexadecimal number `00`-`FF` denoting relative speed where `00` is off and `FF` is maximum speed.

#### AELS (Electro Stimulation Acutator)

Represents TENS with electrodes. Value are four hexadecimal numbers. First byte is mode, the two following bytes define parameters (and differ by mode) and last byte is intensity (`00`-`FF` hexadecimal).

Defined modes:
* `00000000` - off. All other parameters must be also zeroed.
* `010000xx` - continuous. The last byte `xx` means intensity from `00` to `FF`.
* `02rrffxx` - waves. The `rr` means length of the rising stage in seconds, `ff` length of the falling stage in seconds. The last byte `xx` means intensity from `00` to `FF`.
* `03rrhhxx` - climb. The `rr` means length of the rising stage in seconds, `hh` length of the hold of maximum value in seconds. The last byte `xx` means intensity from `00` to `FF`.
* `04zzyyxx` - interrupted. The `zz` means 'on' time in seconds, `yy` is 'off' time in seconds. The last byte `xx` means intensity from `00` to `FF`.
* `05tt00xx` - single pulse. The `tt` means the pulse length in seconds. The last byte `xx` means intensity from `00` to `FF`.
* `06xxxxxx` - `9Fxxxxxx` - reserved.
* `A0xxxxxx` - `EFxxxxxx` - vendor specific.
* `F0xxxxxx` - `FFxxxxxx` - reserved.

#### AGDO (Generic Digital Output Acutator)

Represents generic digital output. Value is either `1` (output active) or `0` (output inactive).

#### AGAO (Generic Analog Output Acutator)

Represents generic analog output. Value is `00` - `FF`.

#### AXnn (Vendor-Specific Acutator)

Vendor may define custom acutators as long as their identifier starts with the letter `X`. Format and meaning of value is left to vendor.