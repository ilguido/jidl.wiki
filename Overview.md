JIDL reads tags (i.e. variables) from PLC devices, it logs read data to a database, then, optionally and eventually, writes some other data to PLC devices. JIDL repeats this loop (read-log-write) continuously until stopped.

JIDL can be useful to debug software, to trace variables, to log activity etc.

JIDL is alpha software and currently insecure in a production environment.

# Usage

Use JIDL as a library for other software or launch one of its user interfaces.

There are currently two user interfaces:
* _com.github.ilguido.jidl.jidlcl_ is a very simple command line interface
* _com.github.ilguido.jidl.gui.jidlss_ is a simple system tray utility, which can be used to load a [[configuration file|Configuration file]] and then launch and stop JIDL

JIDL requires a [[configuration file|Configuration file]] and a [[database|Database]] to start.

## Command line interface

Launch the class _com.github.ilguido.jidl.jidlcl_.

### Command line switches

* _-c <filename>_ select _<filename>_ as a [[configuration file|Configuration file]]
* _-a_ immediately start JIDL

### Controls

* press _s_ to start
* press _p_ to pause
* press _q_ to quit

## System tray utility

Launch the class _com.github.ilguido.jidl.gui.jidlss_.

A right-click on the utility icon opens up a menu. Load a [[configuration file|Configuration file]], start logging data (_i.e._ saving data to a database), stop logging data, or quit JIDL from the menu.

### Command line switches

* _-c <filename>_ select _<filename>_ as a [[configuration file|Configuration file]]; when using this switch, it is not possible to select a different configuration file from the system tray utility
* _-a_ immediately start JIDL

# Utilities

The perl script `ini2db.pl`, found in _build/test/_, can convert an INI file into a SQLite db file, ready to be used with JIDL.

As an example, convert the provided `json.ini` file. You can examine the result with an SQLite editor, as DB Browser for SQLite (https://sqlitebrowser.org/).