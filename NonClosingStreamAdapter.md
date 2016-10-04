# Summary

NonClosingStreamAdapter wraps an existing stream instance and passes through all calls except for Dispose(bool), which is ignored. This is useful when you must pass a stream to another component that insists on closing the stream under various conditions, but you want to retain access to the stream after you're done with that component.

All other methods on this class should be passed through to the wrapped stream, so it will behave the same way.
