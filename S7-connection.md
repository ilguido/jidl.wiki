JIDL uses [PLC4J](https://plc4x.apache.org) to establish a GET/PUT connection to a Siemens PLC.

# Section: _connection_

The title of the section is an alphanumeric mnemonic name for the connection.

## Parameter: type

It is _S7_ for an S7 connection.

## Parameter: address

The IP address of the GET/PUT device.

## Parameter: rack

The rack number of the device.

## Parameter: slot

The slot number of the device.

## Parameter: seconds

The sampling time of the connection, that is the time interval between readings or writings, in seconds.

## Parameter (optional): deciseconds

The sampling time of the connection, that is the time interval between readings or writings, in deciseconds. If this parameter is defined, then the parameter _seconds_ must be omitted. Valid values are between 1 and 9. For sampling times above one second, use the _seconds_ parameter.

## Example

    | ID      | DATA               |
    |---------|--------------------|
    |conn     |[conn]              |
    |         |type=S7             |
    |         |address=192.168.1.1 |
    |         |rack=0              |
    |         |slot=2              |
    |         |seconds=2           |

An S7 connection to the device with address _192.168.1.1_, rack number _0_, slot number _2_. Read and write data every _2_ seconds.

# S7 variables

[[Variables|S7 variable]] can be read or written through an S7 connection.