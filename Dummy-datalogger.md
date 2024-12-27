A dummy datalogger reads its configuration from an INI file instead of a [[database|Database]], and prints all the data to the standard output, without saving it to a [[database|Database]].

# Section: datalogger

## Parameter: name
The name of the configuration file, without path (which is defined by the _dir_ parameter), nor extension (.ini).

## Parameter: dir
The working directory. This is the place where the dummy datalogger looks for its configuration file.

## Parameter: type
Write _dummy_ for the dummy datalogger.

# Example

    [datalogger]
    name=test
    dir=/tmp/dir
    type=dummy

This configuration file: set up a dummy datalogger which reads its configuration from the file `/tmp/dir/test.ini`.
