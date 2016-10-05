# Summary
Calculates the difference between the current stream positon and stream length, allocates a new byte array of that size and reads the remainder of the stream into the array.
Also available as an async overload returning an awaitable task.

# Sample
```c#
using (var fileStream = System.IO.File.OpenRead(@"c:\temp\test.txt"))
{
  var contents = fileStream.ReadAllBytes();
  // contents now contains the full content of the file stream.
}
```