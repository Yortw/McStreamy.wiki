# Summary
Creates a new (Memory) stream using the byte array as the stream contents.

# Usage
```C#
byte[] data = new byte[] { 65, 66, 67, 68 };

using (var stream = data.ToStream())
{
  // stream now contains the bytes from data, and is at position zero.
}
```
