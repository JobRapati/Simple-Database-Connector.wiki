# The selectorderby function

The selectorderby let's you order you selected columns either ascending or descending.

Just like the other functions this function has multiple parameters that are required. But unlike the previous functions this has a parameter that isn't required. So let's take a look at the parameters that aren't required:

The parameters are:
* $columns
* $table
* $columnto_order
* $ASCorDESC

the $ASCorDESC is optional and it's default is ASC or ascending which you can set to ASC if you want but is unnecessary, to set it to DESC or descending we will have to use the parameter.

Let's take a look at how the function would look when using it in a script, again the reference to the class is stored in the $dbconnect variable:

`$dbconnect->selectorderby(columns you want (array), the table you want to select it from, column to order, [ASC or DESC]) //Parameters between [] are optional`

Now if we would use this to actually select things it could look like this:

`$columns = array("column1", "column2");`

`$dbconnect->selectorderby($columns, "table", "column1");`

This way we would select all the rows from column1 and column2 in table "table" in ascending order.
If we want to order it descending it would look as follows:

`$columns = array("column1", "column2");`

`$dbconnect->selectorderby($columns, "table", "column1", "DESC");`

This way, again we select all the rows from column1 and column2 from table "table" but now in descending order