JIDL can read data from a JSON source.

# Section: connection

The title of the section is an alphanumeric mnemonic name for the connection.

## Parameter: type

It is _json_ for a JSON connection.

## Parameter: address

The URL of the JSON source.

## Parameter: seconds

The sampling time of the connection, that is the time interval between readings or writings, in seconds.

## Parameter (optional): deciseconds

The sampling time of the connection, that is the time interval between readings or writings, in deciseconds. If this parameter is defined, then the parameter _seconds_ must be omitted. Valid values are between 1 and 9. For sampling times above one second, use the _seconds_ parameter.

## Example

    | ID      | DATA                                    |
    |---------|-----------------------------------------|
    |jsontest |[jsontest]                               |
    |         |type=json                                |
    |         |address=http://192.168.168.168:8000/json |
    |         |seconds=60                               |

A JSON connection to the source at _http://192.168.168.168:8000/json_. Read data every _60_ seconds.

# JSON variables

[[Variables|JSON variable]] can only be read through a JSON connection.