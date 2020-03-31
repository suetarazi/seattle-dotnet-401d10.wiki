https://docs.microsoft.com/en-us/aspnet/core/data/ef-mvc/complex-data-model?view=aspnetcore-2.0
* Data model is comprised of entity classes.


https://www.tutorialspoint.com/dbms/dbms_overview.htm
* Lots of good definitions of important terms.

Do some research on what a Database Schema is.
What is a Schema? organization of data as a blueprint of how the database is constructed 
Why do we use them? to organize our data
What do they look like? a set of tables
What are the different types of Database Keys? they are attached to the data in the table
What is a Primary Key? Designed to uniquely define table records in a relational db.  It must contain a unique value for each row of data. It cannot contain null values.
What is a Foreign Key? provides a link between data in two tables
What is a Composite Key? combination of two or more columns in a table that can be used to uniquely identify each row in the table. Uniqueness is only guaranteed when the columns are combined.

What are Relationships in a relational database? How data relates to each other
What is a 1:1 relationship? the relationship between two tables where both the tables should be associated with each other based on only one matching row
What is a Many:Many relationship? parent row in one table contains several child rows in the second table, and vice versa
How about a 1: Many? when a parent record in one table can potentially reference several child records in another table
How about Many:1? a child record can link back to several parent records