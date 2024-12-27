A MonetDB datalogger reads its configuration from a MonetDB [[database|Database]]. It saves the data to the same [[database|Database]].

# Section: datalogger

## Parameter: name
The name of the MonetDB [[database|Database]].

## Parameter: dir
The working directory.

## Parameter: type
Write _monetdb_ for the MonetDB datalogger.

## Parameter: username
The user name to log into the [[database|Database]].

## Parameter: password
The password to log into the [[database|Database]].

## Parameter: server
The IP address of the [[database|Database]] server.

## Parameter: port
The port of the [[database|Database]] server.

## Parameter (optional): key
A crytpographic key. If this parameter is defined, then it is used to decrypt login credentials stored on the [[database|Database]].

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

This configuration file: set up a MonetDB datalogger which reads its configuration from the [[database|Database]] _jidldb_ on the remote server listening at _192.168.192.168:5000_.
The login credentials for the server are username _user_ and password _123456_.
