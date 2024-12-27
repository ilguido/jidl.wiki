A Monet DB datalogger reads its configuration from a Monet DB database. It saves the data to the same database.

# Section: datalogger

## Parameter: name
The name of the Monet DB database.

## Parameter: dir
The working directory.

## Parameter: type
Write _monetdb_ for the Monet DB datalogger.

## Parameter: username
The user name to log into the database.

## Parameter: password
The password to log into the database.

## Parameter: server
The IP address of the database server.

## Parameter: port
The port of the database server.

## Parameter (optional): key
A crytpographic key. If this parameter is defined, then it is used to decrypt login credentials stored on the database.

# Example

    [datalogger]
    name=jidldb
    dir=/tmp/dir
    type=monetdb
    username=user
    password=123456
    server=192.168.192.168
    port=50000
    key=mysecretkey

This configuration file: set up a Monet DB datalogger which reads its configuration from the database _jidldb_ on the remote server listening at _192.168.192.168:5000_.
The login credentials for the server are username _user_ and password _123456_.
