JIDL uses [PLC4J](https://plc4x.apache.org) to establish a Modbus TCP connection to a remote Modbus slave.

# Section: _connection_

The title of the section is an alphanumeric mnemonic name for the connection.

## Parameter: type

It is _modbus-tcp_ for a Modbus TCP connection.

## Parameter: address

The IP address of the Modbus slave.

## Parameter: port

The port of the Modbus device.

## Parameter: reversed

For the byte order.

## Parameter: seconds

The sampling time of the connection, that is the time interval between readings or writings, in seconds.

## Parameter (optional): deciseconds

The sampling time of the connection, that is the time interval between readings or writings, in deciseconds. If this parameter is defined, then the parameter _seconds_ must be omitted. Valid values are between 1 and 9. For sampling times above one second, use the _seconds_ parameter.

## Example

    | ID      | DATA               |
    |---------|--------------------|
    |mod      |[mod]               |
    |         |type=modbus-tcp     |
    |         |address=192.168.1.2 |
    |         |port=1522           |
    |         |seconds=5           |

A Modbus TCP connection to the slave listening at _192.168.1.1:1511_. Read and write data every _5_ seconds.

# Modbus variables

[[Variables|Modbus variable]] can be read or written through a Modbus TCP connection.