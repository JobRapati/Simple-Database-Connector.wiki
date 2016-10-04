The selected data that is received by calling any of the select functions is stored in the public `qresult` variable. This variable uses a numeric index with 0 being the first column you gave the select function and so on.

To access the qresult variable just use the following code:

`$db->qresult[0]; //This will return an error when no select function has been called before doing this!`

Where $db again is the instance of the dbconnect class.