# TDCP Over Serial

This document describes [TDCP](TDCP-Standard) communication over serial (RS-232) connection.

## Basics

In [RS-232](https://en.wikipedia.org/wiki/RS-232) context the slave is DCE (data circuit-terminating equipment) and master is a DTE (data terminal equipment).

Devices SHOULD support the following serial connection options:

* Speed: 9600 baud
* Data bits: 8
* Parity: N
* Stop bits: 1

## Message Terminator

In TDCP Over Serial the messages are terminated with `CR` + `LF` characters.

## Communication Handshake

Upon connection, the slave should immediatelly send `TDS:ID` and `TDS:MAP` messages, even uprompted.

## Example communication

Master connects. Slave sends ID and MAP:

    TDS:ID TDCPV=1.0,NAME=My Device,MODEL=TDCS Example Device,VENDOR=ACME Corporation Ltd.,VERSION=1.0.0
    TDS:MAP STMP00=Ambient temperature,SHRS00=Heart rate,AELS00=TENS Channel 1, AELS01=TENS Channel2,AVIB00=Vibrator

Master requests current status:

    TDM:STATUS

Slave responds with temperature 20 °C, heart rate 60 bpm, both TENS channels off and vibrator off:

    TDS:STATUS STMP00=20,SHRS00=60,AELS00=00000000,AELS01=00000000,AVIB00=00

Master requests vibrator to be set to maximum intensity:

    TDM:SET AVIB00=FF

Slave responds with status message, confirming that the vibrator has been set to maximum intensity:

    TDS:STATUS STMP00=20,SHRS00=60,AELS00=00000000,AELS01=00000000,AVIB00=FF