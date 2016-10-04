# The select function

Simple Database Connector makes sure you don't have to write MySQL query's yourself anymore. Just call the function pass on the parameters and the class will do the rest.

To select data from your database there is the "select" function which is looks like this:

`$db->select([array of columns you want to select], [table you want to select it from]);`

The select function requires 2 parameters, the first one being an array containing the columns you want to select. And the second parameter being the table you want to select them from.