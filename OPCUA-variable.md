# Section: _variable reader_

The title of the section is the alphanumeric mnemonic name of the variable, followed by two colons, then the name of the relevant [[OPCUA connection]].

## Parameter: address

This is a valid [PLC4J](https://plc4x.apache.org) address for the variable to read.

## Parameter: type

This can be one of:

* BOOLEAN for a boolean value
* INTEGER for an integer value
* DOUBLE_INTEGER for an integer value
* FLOAT for a floating point value
* REAL for a floating point value
* BYTE for an integer value
* WORD for an integer value
* DOUBLE_WORD for an integer value
* TEXT for a text string

## Example

Table _JIDL Configuration_:

    | ID           | DATA               |
    |--------------|--------------------|
    |tag::opcsrv   |[tag::opcsrv]       |
    |              |address=ns=2;s=S23A |
    |              |type=REAL           |

This configuration reads a floating point value from an OPCUA server.

