JIDL stores all logged data into a database, which is also the database where connections and variables are defined.
Through a connection, JIDL can read and write variables from remote devices, like a PLC.

# Structure of the database

The database has at least 2 tables, more for practical purposes.

## Table: JIDL Diagnostics

This is the table where JIDL logs its activity.

It is made of two columns TIMESTAMP as TEXT, and MESSAGE as TEXT.

### Example

    | TIMESTAMP            | MESSAGE           |
    |----------------------|-------------------|
    |2024-12-12 17:00:16,1 | Start logging     |
    |2024-12-12 17:32:28,4 | Stop logging      |

## Table: JIDL Configuration

This is the table where JIDL reads the configuration of connections and variables.

It is made of two columns: ID as TEXT, and DATA as TEXT. The DATA column contains an INI section for each row. These INI sections define either: a connection to a PLC, a variable to be read from a PLC, a variable to be written to a PLC. The ID cell determines the type of section.

In the case of a connection the ID is just an alphanumeric name. 

In the case of a variable reader the ID is the alphanumeric name of the variable, then two colons, then the alphanumeric name of the connection. 

In the case of a variable writer the ID must be the alphanumeric name of the variable, then two colons, then the alphanumeric name of the connection, then "lesser than", then "minus", then the full name of a variable reader (i.e. including the connection name).

### Connections

JIDL recognizes the following connections:

* [[json|JSON connection]] to a json source (read only)
* [[modbus-tcp|Modbus TCP connection]] to a Modbus TCP source
* [[opcua|OPCUA connection]] to an OPCUA source
* [[s7|S7 connection]] to a Siemens GET/PUT source

### Example

    | ID      | DATA               |
    |---------|--------------------|
    |conn     |[conn]              |
    |         |type=s7             |
    |         |address=192.168.1.1 |
    |         |rack=0              |
    |         |slot=2              |
    |         |seconds=2           |
    |---------|--------------------|
    |tag::conn|[tag::conn]         |
    |         |address=DB1.DBW2    |
    |         |type=INTEGER        |
    |         |                    |

## Tables: _connection name_

For each connection defined in the table _JIDL Configuration_, there must be a table of the same name.

Each one of this connection tables is made of a TIMESTAMP as TEXT column, and a number of columns equal to the number of variable readers defined for that connection, of appropriate type.

### Example

Table _conn_:

    | TIMESTAMP            | tag               |
    |----------------------|-------------------|
    |2024-07-15 18:17:16,0 | 132               |
    |2024-07-15 18:17:18,0 | 135               |
    |2024-07-15 18:17:20,0 | 137               |