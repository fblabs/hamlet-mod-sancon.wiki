HamletMOD is a software for traceability in food industry.

At the moment, HamletMOD works with a mysql database, but I'm planning to transfer it all to postgres too.

So I assume that the user has a working mysql server, to setup the program to work with the database - I will skip the database configuration instructions for now - just go to "setup" ("impostazioni" for the italian version) and add the following required informations:

-**user**: the _database_ user to access the data;
-**password**: the password for that user.
-**indirizzo**: the address of the database server
-**porta**: the server port where on wich the mysql server listens for requests, default is 3306;
-**database**: the database wher to retrieve data, e.g. hamletModDatabase. the database structure
-**connessione**:name for the connection, e.g "pippo"; it would be better that, in case of multiple clients, each one has its connection name.

_the database user is not the frontend user, it has to be configured by the DBA_

once configured save settings and login.
