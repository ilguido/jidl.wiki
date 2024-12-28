# Section: _variable reader_

The title of the section is the alphanumeric mnemonic name of the variable, followed by two colons, then the name of the relevant [[Modbus TCP connection]].

## Parameter: address

This is a valid [PLC4J](https://plc4x.apache.org) address.

## Parameter: type

This can be one of:

* BOOLEAN for a boolean value
* INTEGER for a 16-bit value
* DOUBLE_INTEGER for a 32-bit value
* FLOAT for a 16-bit floating point value
* REAL for a 32-bit floating point value
* WORD for a 16-bit value
* DOUBLE_WORD for a 32-bit value
* TEXT for 127 registers, each containing a character

The default size for a TEXT variable is 127 registers. Put the number of registers between brackets for a text string of different size, _e.g._ TEXT(4) for a string of four registers.

## Example

Table _JIDL Configuration_:

    | ID      | DATA               |
    |---------|--------------------|
    |tag::mod |[tag::mod]          |
    |         |address=40001       |
    |         |type=INTEGER        |
    |---------|--------------------|
    |str::mod |[str::mod]          |
    |         |address=40068       |
    |         |type=TEXT(6)        |
    |         |                    |

# Section: _variable writer_

The title of the section is the alphanumeric mnemonic name of the variable, followed by two colons, then the name of the relevant [[Modbus TCP connection]] then a "lesser than" character, then a "minus" character, then the full name of a variable reader.

## Parameter: address

This is a valid [PLC4J](https://plc4x.apache.org) address.

## Parameter: type

It must be compatible with the source variable.

## Example

Table _JIDL Configuration_:

    | ID                  | DATA                          |
    |---------------------|-------------------------------|
    |dst::mod<-tag::conn  |[dst::mod<-tag::conn]          |
    |                     |address=40002                  |
    |                     |type=INTEGER                   |
    |                     |                               |

This configuration writes the value of _DB1.DBW2_ from a [[S7 connection]] _conn_, to the register _40002_ of Modbus slave _mod_.