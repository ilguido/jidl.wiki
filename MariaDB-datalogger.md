A MariaDB datalogger reads its configuration from a MariaDB database. It saves the data to the same database.

# Section: datalogger

## Parameter: name
The name of the MariaDB database.

## Parameter: dir
The working directory.

## Parameter: type
Write _mariadb_ for the MariaDB datalogger.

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
    type=mariadb
    username=user
    password=123456
    server=192.168.192.168
    port=50000
    key=mysecretkey

This configuration file: set up an MariaDB datalogger which reads its configuration from the database _jidldb_ on the remote server listening at _192.168.192.168:5000_.
The login credentials for the server are username _user_ and password _123456_.
