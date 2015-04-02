# Database setup

Firebird by default acts as the system user, `SYSDBA`. For sanity, we're going to be using a user `meteorpi` with password `meteorpi` on the cameras, and some similar arrangement on the central server (which will not be described here for obvious reasons).

The actual FireBird process runs with the linux user 'firebird' - only this user has direct access to the database files held in `/var/lib/firebird/2.5/data/`. We will use `/var/lib/firebird/2.5/data/meteorpi.fdb` as our database file.

To create this user we need to use the `gsec` tool provided with FireBird 2.5 (you'll need to substitute whatever password you specified on installation of FireBird in the commands below). From the command line, and with the server running (it will be if you followed the description in the software page)

````
gsec -user SYSDBA -password [ADMIN_PASSWORD] -add meteorpi -pw meteorpi
````

To create the database use the `isql`, possibly renamed as `isql-fb` on ubuntu related systems:

````
isql-fb
Use CONNECT or CREATE DATABASE to specify a database
SQL> CREATE DATABASE '/var/lib/firebird/2.5/data/meteorpi.fdb'
CON> USER 'meteorpi' PASSWORD 'meteorpi'
CON> PAGE_SIZE 16384 DEFAULT CHARACTER SET UNICODE_FSS;
SQL> exit;
````

Having created the database, use the `src/sql/camera-schema.sql` script, specifying the user on the isql-fb command line:

````
isql-fb -user meteorpi -password meteorpi -input camera-schema.sql
````

You should now have a database set up which can be used by the various language bindings (node.js and python).

Update (2/4/2015) - there's now a script `rebuild.sh` which, when run with super-user permissions, will delete any existing file, recreate it and source the `camera-schema.sql` to create tables, triggers etc. Saves a bit of time when testing and you're having to repeat the above steps over and over again...