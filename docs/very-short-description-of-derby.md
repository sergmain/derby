# A very short description of Apache Derby 10.17

Condensed from the Apache Derby 10.17 manuals in `docs/html` (Apache License 2.0). Each section names the pages it was
taken from. It describes Derby as a Java application uses it through the Network Server and the network client;
Derby's other deployment option - the engine embedded in the application's own JVM - is not described here.

## 1. What Derby is

Derby is an open-source relational database management system based on Java and SQL, written entirely in Java; it runs
in any certified Java Virtual Machine. Its on-disk database format is portable and platform-independent: a database moves
from machine to machine without changing its data. Derby offers two deployment options: the embedded engine and the
Network Server.

Sources: getstart/cgsintro.html.

## 2. The Network Server

- The Network Server is started from the command line - the scripts `startNetworkServer` (UNIX) and
  `startNetworkServer.bat` (Windows), `java -jar derbyrun.jar server start`, or
  `java org.apache.derby.drda.NetworkServerControl start [-h <host>] [-p <port>]` - or through the `NetworkServerControl`
  API.
- It listens on port 1527 unless `derby.drda.portNumber` names another port; the property is static (the server must be
  restarted for a change to take effect).
- By default it listens only on the loopback address of its machine. `derby.drda.host` makes it listen on one named
  interface; `0.0.0.0` makes it listen on all interfaces. Several servers can run on one machine, each on its own host
  and port. The property is static.
- Started from the command line, the server restricts access to the databases and other Derby files to the operating
  system account that started it.
- `NetworkServerControl ping [-h <host>] [-p <port>]` tells whether the server is running; `sysinfo [-h <host>]
  [-p <port>]` reports system information while it runs. NetworkServerControl commands are run only from the host that
  started the server.
- The server is shut down with `stopNetworkServer`, `java -jar derbyrun.jar server shutdown` or
  `NetworkServerControl shutdown [-h <host>] [-p <port>] [-user <user>] [-password <password>]`. With user
  authentication enabled the shutdown needs a valid user name and password; when the check fails the server keeps
  running. Any user on the server's machine who presents valid credentials may shut the server down. A server that is
  not shut down properly can leave its port blocked.

Sources: adminguide/cadminconfigoverview.html, tadmincbdjhhfd.html, radminconfigportnumber.html, radmindrdahost.html,
tadminconfigverifyingstartup.html, tadminconfig815768.html, tadminconfigshuttingdownthenetworkserver.html,
tadminconfig815333.html.

## 3. Connecting through the network client

- The network client's driver is `org.apache.derby.jdbc.ClientDriver`; it is loaded automatically when a connection is
  requested with a network-client URL.
- The URL is `jdbc:derby://server[:port]/databaseName[;attribute=value[;...]]`. An in-memory database is reached as
  `jdbc:derby://server[:port]/memory:databaseName`.
- The database path separator in the URL is `/`. Neither the database name nor a directory of its path may contain a
  colon, except the drive colon of a Windows path.
- The database name, user, password and attribute values must be convertible to UTF-8, and the database name with its
  attributes must not exceed 1024 bytes in UTF-8.
- A server with user authentication requires a user name and password on every connection.

Sources: adminguide/cadminappsclient.html.

## 4. Databases: creating, finding, shutting down

- `create=true` creates the named database and connects to it. When the database exists already, the connection is made
  to it and an SQLWarning is issued (SQLState 01J01). When the database cannot be created, the connection fails with an
  SQLException saying the database cannot be found.
- The user who creates a database becomes its owner. Without authentication and without a user name, the owner is `APP`,
  which is also the name of the default schema.
- A connection to a database that does not exist, without `create=true`, is refused because the database was not found
  (the error table has a message for this under 08004, "The connection was refused because the database ... was not
  found", and under XJ004, "Database ... not found").
- `shutdown=true` with a database name shuts that database down after a final checkpoint; the next connection boots it
  again. A successful shutdown always ends in an SQLException (the error table lists the message "Database '<name>'
  shutdown." under 08006). With authentication and SQL authorization both enabled, only the database owner may shut the
  database down.
- The system directory, `derby.system.home`, holds one subdirectory per database and the file `derby.properties`. It is
  created at startup when it does not exist; it defaults to the directory Derby was started in. The property is static.

Sources: ref/rrefattrib26867.html, rrefattrib16471.html, rrefproper32066.html, rrefexcept71493.html.

## 5. Users

- `derby.connection.requireAuthentication` turns user authentication on: a connection must then present a valid user name
  and password. It is false by default. With the NATIVE authentication provider, Derby behaves as if it were true. The
  property is set system-wide or per database and is static.
- The manuals strongly urge enabling user authentication and authorization on a Network Server.

Sources: ref/rrefproper27467.html, adminguide/tadmincbdjhhfd.html.

## 6. Data types and limits

- Built-in types: SMALLINT (2 bytes), INTEGER (4 bytes), BIGINT (8 bytes), DECIMAL and its synonym NUMERIC (exact, up to
  31 digits of precision), REAL (4-byte IEEE), DOUBLE PRECISION and its synonym DOUBLE (8-byte IEEE), FLOAT (REAL or
  DOUBLE by its precision), BOOLEAN, CHAR, VARCHAR, LONG VARCHAR, CHAR / VARCHAR / LONG VARCHAR FOR BIT DATA, CLOB, BLOB,
  DATE, TIME, TIMESTAMP (fractional seconds up to nine digits) and XML.
- String limits: CHAR 254 characters, VARCHAR 32,672, LONG VARCHAR 32,700, CLOB and BLOB 2,147,483,647.
- Numeric ranges: SMALLINT -32,768 .. 32,767; INTEGER -2,147,483,648 .. 2,147,483,647; BIGINT
  -9,223,372,036,854,775,808 .. 9,223,372,036,854,775,807; DOUBLE up to +/-1.7976931348623157E+308.
- Identifiers (tables, views, columns, schemas, constraints, indexes, procedures, functions, triggers, cursors,
  savepoints, parameters) are at most 128 characters.
- At most 1,012 columns in a table, 1,012 elements in a select list, 1,012 columns in an ORDER BY clause and 32,767
  indexes on a table; cascaded triggers nest at most 16 deep.

Sources: ref/crefsqlj31068.html, rrefstringlimits.html, rrefnumericlimits.html, rrefidlengthlimits.html,
rrefdbmlimits.html.

## 7. Transactions and locking

- Derby supports the four JDBC isolation levels - READ UNCOMMITTED, READ COMMITTED, REPEATABLE READ and SERIALIZABLE -
  set with `Connection.setTransactionIsolation` or the SQL `SET ISOLATION` statement. READ COMMITTED is the default.
  Inserts, updates and deletes behave the same at every level; only selects differ.
- Setting the isolation level through the network client commits the active transaction, even when the level does not
  change.
- Transactions are controlled through JDBC Connection methods, savepoints included. Result sets are JDBC's: Derby has
  no SQL for manipulating cursors except positioned update and delete. Prepared statements are JDBC's too: Derby has no
  SQL commands for dynamic SQL.
- A transaction waiting for a lock longer than `derby.locks.waitTimeout` (60 seconds by default; -1 means no limit)
  times out with SQLState 40XL1.
- After `derby.locks.deadlockTimeout` (20 seconds by default) Derby checks whether a waiting transaction is in a
  deadlock; the check happens only when this timeout is lower than the wait timeout. Derby then aborts the transaction
  holding the fewest locks, which receives SQLState 40001 with the cycle of locks and waiters in its message.

Sources: devguide/cdevconcepts15366.html, cdevconcepts16400.html, cdevconcepts89097.html, cdevconcepts95005.html,
cdevstandards806118.html; ref/rrefproper10607.html.

## 8. Errors

Derby reports errors as SQLExceptions identified by SQLStates; SQLStates beginning with X are specific to Derby. Among
them:

| SQLState | Meaning |
|---|---|
| 01J01 | warning: the database was not created, the connection was made to the existing one |
| 08001 | a connection to the server could not be established |
| 08004 | the connection was refused (authentication failure, database not found, not the database owner) |
| 08006 | the connection was terminated (network protocol error, database shut down) |
| 22001 | a value was truncated to fit its type's length |
| 22003 | a value is out of its data type's range |
| 22012 | division by zero |
| 23502 | a NULL value in a column that cannot accept one |
| 23503 | a foreign key constraint was violated; the statement was rolled back |
| 23505 | a duplicate value in a unique or primary key constraint or a unique index; the statement was aborted |
| 23513 | a check constraint was violated by an INSERT or UPDATE |
| 40001 | the transaction was chosen as a deadlock victim |
| 40XL1 | a lock could not be obtained within the wait timeout |
| 42X01 | syntax error |
| 42X05 | the table or view does not exist |
| 42Y07 | the schema does not exist |
| XJ004 | the database was not found |

Sources: ref/rrefexcept71493.html.

## 9. Tools

- `ij` is Derby's interactive JDBC scripting tool: it runs SQL scripts against a database and ad hoc queries, in an
  embedded or a client/server environment. The `ij.protocol` property sets the protocol part of the connection URL, so a
  database can be named in short (`connect 'newDB;create=true';`).
- `sysinfo` reports the Derby version and the Java environment.
- `dblook` dumps the DDL of a database, or of the parts of it the options select, to the console or a file:
  `dblook -d <connectionURL> [options]`.

Sources: tools/ctoolsijtools30948.html, rtoolsijpropref35032.html, rtoolssysinfo41288.html, ctoolsdblook.html.
