## LINQ
https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/
* LINQ is a query method that exists in C#
* In LINQ, a query is just like classes, methods, events
* Queries are written against strongly typed collections of objects by using language keywords and familiar operators
* Can perform filtering, ordering, and grouping operations on data sources
* can be used to query and to transform data from any LINQ-enabled data source: SQL db, XML stream, array, list, etc.
* query is not executed until you iterate with a foreach 
* IEnumerable<T> queries are compiled to delegates

https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/introduction-to-linq-queries
* query = an expression that retrieves data from a data source
* 3 parts to a query:
1. obtain (connect to) the data source
1. create the query
1. execute the query
* a LINQ data source is any object that supports the generic IEnumerable<T> interface, or an interface that inherits from it
* Similar to SQL, but syntax is a bit different: The from clause specifies the data source, the where clause applies the filter, and the select clause specifies the type of the returned elements
* query variable just stores the query; it doesn't actually run until you do your foreach



https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/basic-linq-query-operations
* Obtaining a data source - here we use FROM 
* Filtering: use a bool, in this case WHERE
* Ordering: use ORDERBY
* Grouping: use GROUP xxx BY xxx
* Joining: use JOIN xxx in XXX on XXX

https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/linq/walkthrough-writing-queries-linq
* An excellent article detailing how to create a searchable list in C#, then write a query, then use foreach to execute it. 


