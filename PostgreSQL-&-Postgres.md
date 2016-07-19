Taking it from the [PostgreSQL guide](https://www.postgresql.org/files/documentation/pdf/9.5/postgresql-9.5-US.pdf), PostgreSQL is "an object-relational database management system (ORDBMS) based on POSTGRES..." In our case, we'll mostly use it for when we need to access the usat-interactive-admin files to make changes or to add another application. 

At the current moment, the app connects to the production database when ran locally by default. To change this behavior, you'll need to make sure you have Postgres installed and running and then modify the local settings to the point to the local database. 

## PostgreSQL/Postgres? 
But, wait, what is Postgres? Is it different than PostgreSQL? PostgreSQL is a server process, which manages the database files, accepts connections to the database from client applications and performs actions on behalf of the clients. The database server program, on the other hand, is called Postgres. Will you need to know SQL in order to use Postgres? The short and long answer is no. 

Hopefully, you were able to install Postgres through the NPR guide on how to set up your laptop/computer for development. If you have apps for the Postgres or anything related to it, it will cause conflicts with the setup for the local database. 

If not, please check that section out first and then come back for the rest of it. 

## Creating Databases 

In order to create a new database, you will need to enter in the following command in the command line.

`createdb <name of database>` 

In order to delete the database, you must enter the following line. 

`dropdb <name of database>` 

## Starting the Database Server 

In order to access the database, you'll need to start the database server. You have a few o
