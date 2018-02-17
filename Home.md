The *Teledildonics Control Protocol* (TDCP) is a standard (or rather set of standards) for controlling sex toys from computer ot over the computer networks and Internet.

## The standards

* [TDCP Standard](TDCP-Standard)
  * Defines the base TDCP standard, independent on underlying communication protocol.
  * The protocol does not define any security, such as authentication and is intended to be used in cases where the communication channel itself is secure enough (like direct cable connection from computer to the sex toy).
  * [TDCP over serial](TDCP-over-serial) is implementation of this standard over serial connection (RS-232).
* [Authenticated TDCP (ATDCP)](ATDCP-Standard)
  * Encapsulates the base TDCP standard and adds authentication and integrity checks.
  * [ATDCP over IRC](ATDCP-over-IRC) is implementation of this standard over [Interner Relay Chat](https://en.wikipedia.org/wiki/Internet_Relay_Chat)