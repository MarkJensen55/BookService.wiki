You can view the sql queries by outputting the database log to the system.diagnostics.debug console in the context class.  Doing that puts the sql statements into the output window of the debugger.

The query in the get method determines whether or not the related entities are immediately loaded.

In this framework the Id column is used to define the relationships between tables.

If a class has another object as one of it's properties and also has a property whose name is a combination of the other class & Id the framework will recognize the second property as the foreign key.

A circular reference causes an infinite loop that can't be resolved.




