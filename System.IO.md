https://docs.microsoft.com/en-us/dotnet/standard/io/

### File and Stream I/O
Definitions:
* File = an ordered and named collection of bytes that has persistent storage.
* Stream = a sequence of bytes that you can use to read from and write to a backing store, which can be one of several storage mediums (for example, disks or memory).
* I/O = (input/output) the transfer of data either to or from a storage medium. Applies to files and streams. 
* Commonly Used File Directory Classes:
1. File
1. FileInfo
1. Directory
1. DirectoryInfo
1. Path
* Streams involve 3 fundamental operations: Reading, Writing, Seeking
1. Several stream classes exist as well

https://docs.microsoft.com/en-us/dotnet/standard/io/how-to-write-text-to-a-file
### How to write text to a file:
Can use StreamWriter, File or Path to synchronously or asynchronously write text to a file. StreamWriter and File both contain methods that can be used to do this successfully. 

https://docs.microsoft.com/en-us/dotnet/standard/io/how-to-read-and-write-to-a-newly-created-data-file
### How to read and Write to a Newly Created Data File:
As long as you are not dealing with a string, System.IO.BinaryWriter and System.IO.BinaryReader can be used to do this. 