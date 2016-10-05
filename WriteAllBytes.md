# Summary
Writes all bytes from the specified byte array to the stream.

Also available as an async overload that returns an awaitable task.

# Sample
```c#
var bytes = new byte[] { 65, 66, 67, 68 };

using (var stream = System.IO.MemoryStream())
{
  stream.WriteAllBytes(bytes);
  // stream now contains the content of the 'bytes' array.
}
```