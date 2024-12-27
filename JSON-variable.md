# Section: _variable reader_

The title of the section is the alphanumeric mnemonic name of the variable, followed by two colons, then the name of the relevant [[JSON connection]].

## Parameter: address

This is the name of the variable to read.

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
    |tag::jsontest |[tag::jsontest]     |
    |              |address=mytag       |
    |              |type=INTEGER        |

This configuration reads the variable _mytag_ from the Json source _jsontest_. The variable is assumed to be an integer value.