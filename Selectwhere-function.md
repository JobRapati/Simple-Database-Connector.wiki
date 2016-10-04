# The selectwhere function

The selectwhere function is for MySQL query's which requires you to add 2 new parameters. Which will make the call for this function look like this:

`$db->selectwhere($columns, $table, $column, $value);`

In this piece of code $columns is an array containing the columns you want to select. $table is the table you want to select it from, $column is the column you want to have a certain value for the row to be selected, and $value is the value $column should have.