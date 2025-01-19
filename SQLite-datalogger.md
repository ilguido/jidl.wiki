An SQLite datalogger reads its configuration from an SQLite db file. It saves the data to the same db file.

# Section: datalogger

## Parameter: name
The name of the SQLite database file, without path (which is defined by the _dir_ parameter), nor extension (usually .db).

## Parameter: dir
The working directory. This is the place where the SQLite [[database|Database]] file is located.

## Parameter: type
Write _sqlite_ for the SQLite datalogger.

## Parameter (optional): key
A crytpographic key. If this parameter is defined, then it is used to decrypt login credentials stored on the [[database|Database]].

# Example

    [datalogger]
    name=mydb
    dir=/tmp/dir
    type=sqlite

This configuration file: set up an SQLite datalogger which reads its configuration from the [[database|Database]] file `/tmp/dir/mydb.db`.
