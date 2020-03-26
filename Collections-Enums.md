## Collections
https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/collections
* Two ways to group objects: Arrays and Collections
* Collections are more flexible: they can grow or shrink dynamically, can be used as a dictionary (key:value).
* Collection is a class. Therefore, must declare an instance of the class before you can add elements 
* Generics 
1. lists use List<T> 
1. Dictionary <TKey, TValue>
1. Queue<T>
1. SortedList<TKey, TValue>
1. Stack<T>
* Built in methods include RemoveAt, FindInDictionary, ContainsKey, Item[Key], LINQ, CompareTo
* Custom Collections
1. need to use IEnumerable interface and interate using the iterator yield return

## Enums
https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum
* Enumeration type - defined by a set of named constants of the underlying integral numeric type.
* use 'enum' and key word
* allow user to choose preset options, thereby eliminating typos.  Also used for db for this same reason
* Some built in enums include Days, Months

###
C7 in a Nutshell: Ch 7 Collections and Enums (301-313, 324-327, 118-124)
* The MoveNext() moves to the next element in the collection
* IEnumerable and IEnumerator provide minimum functionalty (enumeration only) 
* ICollection - also has Count property
* IList and IDictionary<K,V> interfaces - Maximum functionalty: includes random access by index/key
* Enums is a special value type that assigns a numeric value to each option