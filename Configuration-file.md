JIDL reads its configuraton from an INI file.

The configuration file includes one section with the configuration of the database (called _datalogger_ in JIDL) or the path to another INI file if the dummy _datalogger_ is used.

Example:

    [datalogger]
    type=sqlite
    name=mydb
    dir=/var/db/


# Section: datalogger

JIDL currently supports 4 different dataloggers:

* _dummy_ which does not save data to a database, but just prints it out to the standard output
* _sqlite_ to save data onto a SQLite database
* _mariadb_ to save data onto a MariaDB database
* _monetdb_ to save data onto a MonetDB database