JIDL reads its configuraton from an INI file.

The configuration file includes one section with the configuration of the database (called _datalogger_ in JIDL) or the path to another INI file if the dummy _datalogger_ is used.

Example:

    [datalogger]
    type=sqlite
    name=mydb
    dir=/var/db/


# Section: datalogger

JIDL currently supports 4 different dataloggers:

* [[dummy|Dummy datalogger]] which does not save data to a database, but just prints it out to the standard output
* [[sqlite|SQLite datalogger]] to save data onto a SQLite [[database|Database]]
* [[mariadb|MariaDB datalogger]] to save data onto a MariaDB [[database|Database]]
* [[monetdb|MonetDB datalogger]] to save data onto a MonetDB [[database|Database]]