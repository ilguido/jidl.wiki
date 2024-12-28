# Section: _variable reader_

The title of the section is the alphanumeric mnemonic name of the variable, followed by two colons, then the name of the relevant [[S7 connection]].

## Parameter: address

This is a valid [PLC4J](https://plc4x.apache.org) address.

## Parameter: type

This can be one of:

* BOOLEAN for an S7 _BOOL_ value
* INTEGER for an S7 _INT_ value
* DOUBLE_INTEGER for an S7 _DINT_ value
* REAL for an S7 _REAL_ value
* BYTE for an S7 _BYTE_ value
* WORD for an S7 _WORD_ value
* DOUBLE_WORD for an S7 _DWORD_ value
* TEXT for an S7 _String_ value (starting address DBu.DBXv.0)

The default size for a TEXT variable is 254 bytes. Put the number of bytes between brackets for a text string of different size, _e.g._ TEXT(5) for a string of five characters.

## Example

Table _JIDL Configuration_:

    | ID      | DATA               |
    |---------|--------------------|
    |tag::conn|[tag::conn]         |
    |         |address=DB1.DBW2    |
    |         |type=INTEGER        |
    |---------|--------------------|
    |str::conn|[str::conn]         |
    |         |address=DB1.DBX10.0 |
    |         |type=TEXT(16)       |
    |         |                    |

# Section: _variable writer_

The title of the section is the alphanumeric mnemonic name of the variable, followed by two colons, then the name of the relevant [[S7 connection]] then a "lesser than" character, then a "minus" character, then the full name of a variable reader.

## Parameter: address

This is a valid [PLC4J](https://plc4x.apache.org) address.

## Parameter: type

It must be compatible with the source variable.

## Example

Table _JIDL Configuration_:

    | ID                  | DATA                          |
    |---------------------|-------------------------------|
    |dst::conn<-tag::conn |[dst::conn<-tag::conn]         |
    |                     |address=DB2.DBW2               |
    |                     |type=INTEGER                   |
    |                     |                               |

This configuration writes the value of _DB1.DBW2_ to _DB2.DBW2_.