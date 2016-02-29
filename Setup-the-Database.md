# Prerequisite

It is necessary to have a functional MariaDB/MySQL-Server and a new account for the core.
This account can be locked to the databases which we are creating in the next steps.


# Lost&Found

The SQL-Files can be found [here] (https://github.com/GiR-Zippo/Strawberry335/tree/master/sql/base), don't worry we need all of them.


# Setting up the databases

I'll use the standard mysql-client, cuz it's better for big files.

Lets start:

`$mysql -u root -p`

This will connect you to your databaseserver.

Let's create some databases.


`CREATE DATABASE AUTHDATABASE;`

`CREATE DATABASE CHARACTERDATABASE;`


`USE AUTHDATABASE;`

`\. auth_database.sql`


`USE CHARACTERDATABASE;`
`\. characters_database.sql`


USE LOGDATABASE;

\. log_database.sql

CREATE DATABASE LOGONDATABASE;

USE LOGONDATABASE;

\. logon_database.sql`

TODO: Add the Worlddatabase.

