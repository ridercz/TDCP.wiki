## Purpose

This document defines the *Teledildonics Control Protocol* (TDCP), a protocol for controlling sex toys from computer and over the computer networks such as Internet.

This document defines the base TDCP standard, the communications parties and messages that are being exchanged. It does not care about the communication channel used to send the messages.

## Parties

TDCP recognizes *Slave*, *Master* and *Gateway* devices.

### TDCP Slave

The slave device is the sex toy. It contains some sensors and acutators.

* Sensors measure some kind of data and report the measured values to a master device. Typical examples of sensors may be a ambient temperature sensor, heart rate sensor, digital contact (open/closed), analogue contact, speed, bearing and geographic position etc.
* Acutators do something to the outside environment and device users and are controlled by the master device. Typical examples of acutators are vibration motors, TENS devices or generic digital or analogue contacts.

The slave devices SHOULD allow user to turn the individual sensors and acutators on or off. If sensor or acutator is turned off, the device should behave as it would not exist. 

For acutators, the slave devices MAY allow users to limit their maximal parameters, ie. maximal intensity of TENS stimulation. If the master device sets the acutator parameters outside the allowed range, the slave device MUST limit the parameters to tr specified limits.

### TDCP Master

The master device controls the sex toy. It might be controlled directly by the user of the slave device or by someone else, either locally or remotely.

The master device typically offers some kind of user interface to control the slave device. It can be specific to a given slave device or a generic one, capable to control any TDCP-compatible slave. The device map capability is provided for masters to get capabilities of slave devices and dynamically generate the user interface.

### TDCP Gateway

Gateways act as intermediaries and have characteristics of both masters and slaves. They can join multiple slaves together, add some own functionality and/or offer translation between different implementation of the protocol.

Typical example of TDCP Gateway might be software running on user's computer or mobile device. It might for example translate local TDCP communication with cable- or Bluetooth controlled Slave to [ATDCP over IRC](ATDCP-over-IRC) and allow the slave to be controlled over the Internet. 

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

    TDS:ID NAME=device name,MODEL=device model,VENDOR=device vendor,VERSION=device version

* `NAME` is arbitrary string. The device SHOULD allow user to set custom name, if practical.
* `MODEL` and `VENDOR` are arbitrary strings defined by vendor.
* `VERSION` is numeric version number in the `major.minor.revision` format, ie. `1.0.0`.

**Example:**

    TDS:ID NAME=My Device,MODEL=TDCS Example Device,VENDOR=ACME Corporation Ltd.,VERSION=1.0.0