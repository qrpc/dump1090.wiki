# Welcome to the dump1090 wiki!
## Project Notes
### Database

The sqlite3 database at icao/icao.db contains over 300k aircraft.  This version of dump1090 uses that database to look up the tail number and type of aircraft.

Todo: Make the location of the database more flexible & expand the database.

### Logging

In interactive mode, with --log _filename_ selected, this version writes data to the given file once an aircraft is dropped from its internal array.

Todo:  Include command line options to select logging






