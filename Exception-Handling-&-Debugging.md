# Exception Handling & Debugging

[https://docs.microsoft.com/en-us/dotnet/standard/exceptions/how-to-use-the-try-catch-block-to-catch-exceptions](https://docs.microsoft.com/en-us/dotnet/standard/exceptions/how-to-use-the-try-catch-block-to-catch-exceptions)Try – Catch blocks can be used to send specific errors based on what failed.

https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/statement-keywords
throw, try-catch, try-finally, try-catch-finally

## C# 7.0 in a Nutshell - pg. 158 - 166 
* Try-Catch - tries to run a method and then, "catches" the error and returns and error message. 
* Try-Catch-Finally - same as above, but finally is always run and often consists of disconnecting things that may leave things vulnerable (ex. disconnect network, etc)
* Throw - Stops the code at this point. Can also throw all the way back down the stack to Main.



https://en.wikipedia.org/wiki/Therac-25
Therac-25 was a computer controlled radiation therapy used in 1982. It had several problems:
-	Poor engineering design
-	Lack of outside testing
-	Was never tested until it was assembled in the hospital where it was used
-	No user guide to error codes
-	Reused code from previous models
-	No hardware error locks like in previous models
As a result, several patients were delivered radiation that was 100x the intended amount and three of them died as a result. 

https://en.wikipedia.org/wiki/Ariane_5
First test flight in 1996 failed 37 seconds after launch due to a software problem: There was an operand error that resulted from a data conversion from a 64-bit float point value to a 16-bit signed int value, but the float point value was too large and resulted in an error. 
