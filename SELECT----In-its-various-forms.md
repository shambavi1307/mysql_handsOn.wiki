###  Query 1: Basic select query

Syntax: select column_names from tableName;   -- this pulls mentioned columns from the table <br /><br />
Example: select * from persons;  -- this pulls all columns from persons table.

![image](https://github.com/shambavi1307/mysql_handsOn/assets/141352471/d265b638-d03c-4927-871d-f0c6bde0536e)


### Query 2: Select with WHERE clause which contains constraints on the selection of records(rows) <br /><br />
Syntax: select column_Names from tableName where condition1 AND condition2
Example: select * from persons where City = "Bengaluru" and marks > 20

![image](https://github.com/shambavi1307/mysql_handsOn/assets/141352471/380d5667-7ad3-4efe-a137-89317eeb109c)

### Query 3: Max Min difference -- calculate difference between max and min of a column from a table<br /><br />
Example:  Select(max(marks)-min(marks)) from persons;

![image](https://github.com/shambavi1307/mysql_handsOn/assets/141352471/93b83be7-bf03-4f1c-b686-db85c4062fd6)

