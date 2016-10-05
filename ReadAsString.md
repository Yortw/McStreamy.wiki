# Summary
Reads from the current point in the stream to the end and returns the contents as a stream. An overload exists to specify the text encoding to use when converting the stream bytes into a string. If no encoding is specified then UTF8 is assumed.

Also available as an async overload returning an awaitable task.
 
# Sample
```c#
using (var fileStream = System.IO.File.OpenRead(@"c:\temp\test.txt"))
{
  var contents = fileStream.ReadAsString();
  // contents now contains the full content of the file stream as a string.
}
```