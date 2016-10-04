# The connect function.

The connect function is the first you want to call when using the Simple Database Connector. The function requires 4 parameters which are the hostname of your database, your username, your password and the database you want to connect to.
So it would look something like this when connecting to a local database setup by mamp:

`$db->connect("localhost", "root", "root", "database");`