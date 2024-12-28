JIDL uses [PLC4J](https://plc4x.apache.org) to establish an OPCUA connection to a remote OPCUA server.

# Section: _connection_

The title of the section is an alphanumeric mnemonic name for the connection.

## Parameter: type

It is _opcua_ for an OPCUA connection.

## Parameter: address

The IP address of the OPCUA server.

## Parameter: port

The port of the OPCUA server.

## Parameter (optional): path

The path on the OPCUA server. Default value: _/_.

## Parameter: discovery

The discovery option of OPCUA. A boolean value _0_ or _1_.

## Parameter (optional): username

The user name to log into the OPCUA server. This can be either plain text or encoded. If it is encoded, it must be a BASE64 encoded value of an [[encrypted|Encryption in JIDL]] user name.

## Parameter (optional): password

The password to log into the OPCUA server. This can be either plain text or encoded. If it is encoded, it must be a BASE64 encoded value of an [[encrypted|Encryption in JIDL]] password.

## Parameter (optional): salt

A Base64 encoded salt value to [[decrypt|Encryption in JIDL]] the _username_ and _password_ parameters.

## Parameter (optional): iv

A Base64 encoded initialization vector to [[decrypt|Encryption in JIDL]] the _username_ and _password_ parameters.

## Parameter: seconds

The sampling time of the connection, that is the time interval between readings or writings, in seconds.

## Parameter (optional): deciseconds

The sampling time of the connection, that is the time interval between readings or writings, in deciseconds. If this parameter is defined, then the parameter _seconds_ must be omitted. Valid values are between 1 and 9. For sampling times above one second, use the _seconds_ parameter.

## Example

    | ID      | DATA               |
    |---------|--------------------|
    |opcsrv   |[opcsrv]            |
    |         |type=opcua          |
    |         |address=192.168.0.1 |
    |         |port=4840           |
    |         |path=OPCUA_test     |
    |         |discovery=0         |
    |         |username=ZgaANbn... |
    |         |password=tmtqR23... |
    |         |salt=1pSdmpHYlew... |
    |         |iv=eKMVFwg/CnXwg... |
    |         |deciseconds=5       |

An OPCUA connection to the server listening at _192.168.0.1:4840_. Path on the server: _/OPCUA_test_. No discovery. 
Login credentials with encrypted username and password, the key must be stored in the [[configuration file]]. Read and write data every _0.5_ seconds.

# OPCUA variables

[[Variables|OPCUA variable]] can be read or written through an OPCUA connection.